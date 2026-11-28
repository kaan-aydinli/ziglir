# NOEMA v3 — Ingest Ölçeklenebilirlik Raporu (kapasite sınırını kaldırma)

**Tarih:** 2026-11-26 (Adım 1–3) · **2026-11-28 (Adım 4)** · **Branch:** `arena/ca2f152c-ziglir`
**Kapsam kararı (kullanıcı, 2026-11-26):** *ingest* (veri işleme) kapasitesini kaldır; model grafiği sabit kapasiteli kalır. Önce LIR dilini olgunlaştır, sonra LIR içinde çöz.
**Kapsam genişletmesi (kullanıcı, 2026-11-28):** *"kapasite sınırı olmasın … öğrenilen veri sınırı olmasın"* → model grafiğinin kendi sabit kapakları da kaldırıldı (Adım 4). Bölüm 4.2 buna göre yeniden yazıldı.
**Kural:** Tüm sayılar gerçek ölçümlerdir (`/proc VmHWM` peak RSS, gerçek eğitim/inference çalıştırmaları). Uydurma sonuç yok.

---

## 1. Sorun: capacity ceiling nerede idi

| Sınır | Eski değer | Etki |
|---|---|---|
| Corpus RAM'e tümü | **4 MiB cap** (`nv3_ut_read_file_cap`) | >4 MiB corpus **sessizce** ilk 4 MiB'e kırpılırdı (`ok=1`, hata yok) |
| Server upload cap | 64 MiB | 4–64 MiB yüklemeler **%75+ sessiz veri kaybı**na uğrardı |
| Derin shard okuma | `nv3_pread_slice` offset 0'dan atlar | **O(offset)** — 256 MB'dan 8 bayt = 63 ms |
| Pozisyonel I/O builtin | **yok** (`@lseek/@pread/@mmap` tanımsız) | thread-safe rastgele erişim imkânsız |

**Ölçülen kanıt (16 MB corpus):** eski trainer `soa_docs=5584` (kırpylmış), %75 veri kaybı, `ok=1`.

Adım 1–3 SoA **veri deposu** yolunu düzeltti, ama grafiğin kendisi hâlâ dört sabit
sayıyla ne kadar verinin *öğrenilebileceğine* karar veriyordu ve bunların üçü
sessizce başarısız oluyordu:

| Sınır (grafik ingester'ı) | Eski değer | Etki |
|---|---|---|
| `NV3_SYN_MAX_ATOMS` | **24576** | Sözlük dolunca `intern_atom` -1 döner, tokenizer'ın `if wid >= 0`'ı kelimeyi **sayaçsız, hatasız** atar |
| `NV3_SYN_MAX_ARENA` | **393216 (384 KiB)** | Aynı sessiz yol — kelime baytları sığmaz, kelime kaybolur |
| `NV3_SYN_MAX_TOKS` | **131072** | Doc döngüsünün **kendi koşulu** ingest'i durdurur |
| `NV3_SYN_MAX_TOPICS` | **1024** | `n_docs < MAX_TOPICS` doc'ları **kaydetmeyi** durdurur |
| Loader tavanları | `na <= 24576`, `alen <= 2 MiB` | Meşru büyük bir grafiği **diskten reddeder** |
| Trainer örnek cap'i | `read_file_cap(in_txt, 4194304)` | Model grafiği corpus'un yalnız ilk **4 MiB**'inden öğrenirdi |

**Ölçülen kanıt (aynı 12000 doc / 3.416.876 B corpus):** eski grafik
`atoms=10256 arena=152812 topics=1024` → corpus'un **%8,5**'i öğreniliyor, `ok=1`.

---

## 2. Yapılanlar (3 atomik adım, PoC-first)

### Adım 1 — Dil olgunluğu: `@pread` / `@pwrite` / `@lseek` (commit `6c045f8`)
O(1), stateless, **thread-safe** pozisyonel I/O. 4 backend'de implement (native x86-64 SYS_pread64=17/pwrite64=18/lseek=8; VM `File.pread/pwrite/seek*`; C POSIX `pread/pwrite/lseek`; wasm32-wasi `-ENOSYS`, mevcut `@open/@read` ile tutarlı). `call_read`'in fail-closed negatif-count trap (ud2) + ptr/len bounds kontrolü birebir korundu.

**PoC ölçümü (256 MB dosya, offset 256 MB'dan 8 bayt okuma):**

| yol | süre |
|---|---|
| eski skip-read (`nv3_pread_slice`) | **63.245.101 ns (63 ms)** — O(offset) |
| yeni `@pread` (native) | **1.484 ns** — O(1) |
| **kazanç** | **~42.000×** |

`@pread` stateless doğrulandı: çağrı sonrası dosya offset'i değişmedi (`pos_after_pread=268435456`) → paralel shard worker'ları paylaşılan offset'te yarışmaz.

### Adım 2 — Sınırlı-bellekli streaming multi-shard ingest (commit `35385ee`)
`nv3_stream_pack_shards(in_path, out_root, chunk_bytes, prov, ...)`: corpus'u **sabit boyutlu pencere**den akıtır (O(chunk) bellek, corpus boyutundan **bağımsız**), her `<veriayrimi>` doc'unu mevcut `nv3_soa_pack_veriayrimi` ile `out_root/shard_N`'e paketler. Chunk reads `@pread` ile.

**Sınır güvenliği (sessiz kırpma/fallback yok):**
- Chunk sınırını aşan doc → sonraki pencereye **taşınır** (bölünmez/kaybolmaz).
- Work buffer'dan büyük tek doc → **fail-closed** `NV3_STREAM_ERR_DOC_TOO_LARGE`.
- Read/short-read/pack hatası → negatif error code; kısmi ingest asla success sayılmaz.

**Ölçülen bellek (native, `/proc VmHWM` peak RSS):**

| corpus | chunk | shard | docs | peak RSS |
|---|---|---|---|---|
| 16 MB | 256 KiB | 65 | 22.351 | **21,8 MB** |
| 32 MB | 256 KiB | 129 | 44.669 | **21,8 MB** ← corpus 2×, RSS aynı |
| 32 MB | 4 MiB | 9 | 44.669 | 123,0 MB ← chunk 16×, RSS ~5,6× |

→ **Bellek `chunk_bytes` ile ölçeklenir, corpus boyutuyla DEĞİL.** Tüm doc'lar korundu.

### Adım 3 — Streaming'i üretim trainer'ına bağla (commit `0eda3f1`)
Upload trainer artık SoA shard'ını RAM'deki örnekten paketlemek yerine **tüm corpus'u** `NV3_UT_STREAM_CHUNK=1 MiB` pencereyle `out_soa/shard_N`'e akıtıyor; shard başına `manifest_guard`-uyumlu `shard_meta.json` yazıyor. Başarısız/kısmi ingest **fail-closed** (`error=soa_stream_ingest_failed`).

**16 MB corpus, eski vs yeni:**

| | soa_docs | shard | veri kaybı |
|---|---|---|---|
| eski (4 MiB cap) | 5.584 | tek | **%75 sessiz** |
| yeni (streaming) | **22.351** | 17 | **yok** |

**Tam trainer, 12 MB kaliteli corpus** (12.800 topic, 64.067 cümle, %100 benzersiz):
```
ok=1 topics=1024 atoms=1133 bigrams=4613 trigrams=10545
forbidden_4grams=17806 forbidden_sentences=5141 npg_steps=16
anti_verbatim_audit_ok=1 soa_docs=12800   (12 shard)
trainer peak RSS = 35,9 MB   wall = 16,2 s
```
Inference (aynı checkpoint, gerçek üretim):
- *Karadeniz…yağış rejimi* → 280 B: *"Kıyı ile dağ arasındaki uyum. Böylece Karadeniz yayla ekosistemlerinde erozyon kontrolü öne; yağış rejimi ve toprak geçirgenliği birlikte değerlendirilerek…"*
- *Yenilenebilir enerji…frekans* → 250 B: *"Enerji depolama tesislerinde en az ilkesi öne; … frekans kararlılığı için … kesinti süreleri kısalır."*
- *Seramik…sır kalitesi* → 247 B: *"Sır kimyası çalışmalarında … uzun vadeli bakım kalitesi ölçülebilir biçimde. Uygulamada seramik atölyelerinde sır kimyası."*

Hepsi `output_mode=noema_v3_weight_generation`, `anti_verbatim_verified=1`, `max_corpus_ngram_run=4`.

---

### Adım 4 — Grafik ingester'ı kapasitesi dinamik (2026-11-28)

**Faz A — sabit kapaklar yerine büyüyebilen yapılar.** Dört `NV3_SYN_MAX_*` →
beş `NV3_SYN_INIT_*` **başlangıç** boyutu + 2× büyüme: atom tabloları, arena,
intern hash tablosu, token akışı, doc indeksi. `@realloc` dilde yok, bu yüzden
her büyüme malloc-kopyala-free ve **önce tüm yeni tahsisler yapılıyor** (kısmi
büyüme durumunda eski yapı bozulmadan fail-closed dönüş). Gerçek tahsis hatası
hâlâ sessiz değil: `ING_OOM_*` bayrağı + sayılan kayıp (`gh[26]` bayraklar,
`gh[27]` kayıplar). Telemetri artık yalan söylemiyor: ilk tahsis büyüme olarak
sayılmıyor (küçük corpus `ingest_flags=0`).

Güvenlik kanıtı: başlangıç tahsisleri eski sabitlere **eşit**, yani önceden sığan
bir corpus hiçbir büyüme yolu almaz, probe sırası değişmez, atom id kaymaz.
Ölçüldü — 40-doc corpus'ta yama öncesi/sonrası kod **stdout `diff` boş**, `.nv3g`
**`cmp` eşit**, md5 `194d00fdcf8aab180674408f860a851b` her ikisinde.

**Faz B — 20-bit paketleme tavanı.** Bigram/trigram kenarları `(src << 20) | dst`
anahtarıyla sayılıyordu → atom 1048576'da `dst` bitleri `src`'ye taşar ve grafik
**hata vermeden yanlış kenar listesi** üretirdi. Sözlüğü sınırsız yapmak bu tavanı
da kaldırmayı zorunlu kıldı: shift artık **31** (id ≤ 2^31, anahtar pozitif kalır,
imzalı sort hâlâ `(src,dst)` sıralar). Trigram anahtarı **diske yazıldığı için**
shift formatın parçası: `gh[28]`'de taşınır, yeni graflar **sürüm 2** kaydedilir,
**sürüm 1 dosyaları yüklenir ve yazıldıkları shift ile aranır**
(`noema_v3_synth.lir` trigram araması `let ish = gh[28]`). Yanlış shift "daha az
bulmak" değil "hiç bulmamak" demek. Loader'ın iki sabitinin yerine tavanı olmayan
daha güçlü kontrol: her atom arena'da en az 1 bayt kaplar → `na <= alen`, ve
`@lseek(fd,0,SEEK_END)` ile okunan gerçek dosya boyutu istenen arena + 6 atom
tablosu + CSR başlığını içermeli (bozuk bir header en fazla kendi dosyasının ~2
katını isteyebilir).

**Faz C — trainer corpus'un tamamını okur.** `nv3_ut_read_file_cap(path, cap)`
büyük bir dosyanın ilk `cap` baytını döndürür ve "corpus 4 MiB" ile "corpus 16 MiB
ve dörtte üçünü kaybettin" arasında **ayırt edilemez** bir sonuç verir. Yeni
`nv3_ut_read_file_whole` boyutu dosyanın kendisinden alır (`@lseek`), tam o boyutta
buffer açar ve kısa okuma **hatadır**. Bellek yetmezse `error=failed_to_read_input_txt`
ile fail-closed; kısmi corpus'la eğitim yok. Zarfa üç alan eklendi:
`corpus_bytes=`, `ingest_flags=`, `ingest_loss=`.

**Ölçülen sonuçlar (gerçek çalıştırmalar):**

| Corpus | Eski | Yeni |
|---|---|---|
| 12000 doc / 3,42 MB (grafik) | `atoms=10256 arena=152812 topics=1024` | `atoms=120016 arena=1928972 topics=12000` · `ingest_flags=31` · `ingest_loss=0` |
| 28000 doc / 6,04 MB (trainer, E2E) | `topics=19564 atoms=156636` (4 MiB ön ek) | `topics=28006 atoms=224171` · `ok=1` · `anti_verbatim_audit_ok=1` · exit=0 |
| 40 doc (sığan corpus) | md5 `194d00fd…` | **bayt-özdeş**, `ingest_flags=0` |

`topics=28006` eski 1024 kapağının **27 katı**, `atoms=224171` eski 24576'nın
**9,1 katı** — ve trainer'ın `.npg3`/`.nv3g` çıktısı hâlâ üretim denetimini
(`phase10_prod_audit.py` bölüm 1–6) geçiyor.

**Kalıcı test:** `ai/tests/noema_v3_15_dynamic_ingest_capacity.lir` (native + c)
6 kontrol pinliyor: sığan corpus hiçbir şey büyütmez · dört kapak da aşılır ·
token akışı büyür · hiçbir şey düşmez (`flags=31`, `loss=0`) · v1 üretim
checkpoint'i hâlâ yüklenir ve kendi shift'i (20) ile gelir · v2 roundtrip tüm
sayıları ve shift'i korur.

**VM backend bilinçli olarak hariç.** VM heap'i 1 GiB'lik sanal adres penceresi
(`HEAP_BASE 0x4000_0000` … `ARRAY_TAG 0x8000_0000`) ve `@free` bu pencereyi
**geri almıyor**; `next_heap_addr` yalnız ileri gidiyor. Ölçüldü: 1500 doc VM'de
çalışıyor, 2000 doc `error.OutOfMemory` ile ölüyor — kelime başına geçici
buffer'lar pencereyi tüketiyor. Eski ingester 2000 doc'ta VM'de *çalışıyordu*,
çünkü 1024'ten sonrasını sessizce atıyordu. Yani bu bir ingester özelliği değil,
VM allocator özelliği: pencereyi genişletmek `ARRAY_TAG/MAP_TAG/CHAN_TAG`'i
taşımak + serbest aralıkları yeniden kullanmak demek (aşağıda, bölüm 4.6).

---

## 3. Regresyon durumu

| Suite | sonuç |
|---|---|
| `ai/run_tests.py` | **220/0** (yeni `noema_v3_14_stream_ingest` ×3 backend dahil) |
| `tests/backend_test.py` | **8/8 OK** (yeni `test_positional_io_pread_pwrite_lseek` ×3 backend ×3 seviye) |
| `zig build test` | **exit 0** |
| `phase10_prod_audit.py` | **[1]–[7] OK** (özellikle [5] upload training: exit=0, checkpoint'ler, non-verbatim chat) |

> phase10'un son canlı-HTTP adımında `401 Unauthorized` görülüyor — bu Issue #4'ün auth kapısının audit'in credential'sız isteğini reddetmesi; ingest/trainer ile **ilgisiz**, önceden var olan durum.

---

## 4. Dürüst fizik: "petabayt" için kalan nedir

Bu çalışma **ingest capacity ceiling'i kaldırdı** ve **sınırlı bellekli streaming + multi-shard** mimarisini kurdu. Gerçek PB için dürüst durum:

1. **✅ İşleme/ingest artık sınırsız (disk-bound):** corpus boyutundan bağımsız O(chunk) bellek ile herhangi büyüklükte veri akıtılıp shard'lanabilir. 32 MB'ta kanıtlandı; mimari (N shard, sabit bellek) PB'a uzanır.

2. **✅ Model grafiği kapasitesi de kaldırıldı (Adım 4, 2026-11-28).** Dört `NV3_SYN_MAX_*` sabiti yok; atom/arena/hash/token/doc yapıları büyüyor, loader tavanları dosya-boyutu çapraz kontrolüyle değişti, 20-bit paketleme tavanı shift 31 + sürüm 2 ile kaldırıldı, trainer corpus'un tamamını okuyor. **Kalan sınır bellek:** grafik metni + sözlüğü + kenar listelerini RAM'de tutar (ölçülen: 6 MB corpus → 224171 atom, ~10 MB graf), yani corpus boyutuyla ~lineer RAM. PB veri için disk-resident grafik (shard'lı sözlük, `@pread` ile sayfa sayfa arama) gerekir — mimari buna uygun ama **yapılmadı**, bu yüzden "PB grafiği" iddiası yok.

3. **⚠️ Disk genişlemesi:** SoA shard formatı girdi başına ~6,1 bayt yazar (stream 1 + prov 1 + reset 1/8 + weight f32 4 + docs.idx). 1 PB corpus → **~6,1 PB shard depolama**. Bu formatın kendisinden gelir; sıkıştırma/sparse-prov gelecekte azaltabilir.

4. **⚠️ Yatay dağıtım:** Tek makine PB'ı diskte tutabilir ama **tek sandbox fiziksel olarak PB demonstrate edemez**. Multi-shard formatı + thread-safe `@pread` paralel/dağıtık ingest'i **mümkün kılar** (her worker kendi offset aralığını `@pread` edip kendi shard'ını paketler); mevcut streaming sıralıdır, paralel worker fan-out bir sonraki optimizasyondur.

5. **⚠️ VM heap penceresi (1 GiB, geri alınmaz):** `--backend=vm` kendi tavanını koruyor: `allocHeap` her tahsise yeni bir sanal adres verir ve `@free` `next_heap_addr`'ı geri almaz, bu yüzden kümülatif tahsis (canlı küme değil) 1 GiB'ı geçemez. Büyük corpus'lar native/c'de çalışır. Çözüm: serbest aralıkları yeniden kullanan bir serbest liste ya da tag'leri (`ARRAY_TAG/MAP_TAG/CHAN_TAG/MUTEX_TAG/FN_TAG`) yukarı taşıyıp pencereyi genişletmek.

6. **⚠️ Manifest digest yolu hâlâ 32 MiB'lik tek sabit taşıyor.** `@sha256` tek-atış olduğundan `shard_meta.json` bir dosyanın özetini çıkarmak için dosyanın tamamını **tek bitişik buffer**'da istiyor. Corpus artık kapaksız olduğu için `weight.bin` (= 4 × stream) 32 MiB'ı aşabilir; bu durumda giriş **sessizce yanlış yayınlanmaz** — `shard_meta_omitted=` basılır ve giriş atlanır (fail-closed, gürültülü). Cap'i yükseltmek çözüm değil: sayıyı taşır ve ~4× corpus dosyayı RAM'e alarak peak belleği `main_buf`'ın çok üstüne çıkarır. Gerçek çözüm **streaming digest** (init/update/final) = artımlı bir `@sha256` builtin'i. Bu turun kapsamı dışında bırakıldı; bilinen tek kalan keyfi sabit budur.

7. **⚠️ Model derinliği hâlâ sabit:** `NV3_NUM_SLICES=30` dilimi tek tek sayılıyor; genişlik (`d_model/d_k/d_h`) kapaksız ve ölçüldü — `d_model:2048` için 80.777.484 parametre / **2465,5 MiB** peak RSS (32 B/param = params+grads+Adam m+v, f64). Tavan makine RAM'i. Derinliği dinamik yapmak ayrı bir iş (dilim döngüsünün veri-güdümlü olması gerekir).

8. **⚠️ Geçici pack belleği:** `nv3_soa_pack_veriayrimi` doc başına ~24×/byte geçici in-RAM genişleme yapar (prov/reset/weight i64/f64), chunk ile sınırlı. Küçük chunk belleği düşük tutar; disk formatlarını doğrudan kaynak baytlardan yazmak bu geçici maliyeti kaldırır (gelecek optimizasyon).

---

## 5. Değiştirilen dosyalar

| Dosya | Değişiklik |
|---|---|
| `src/bootstrap/ir.zig` | `call_pread/call_pwrite/call_lseek` IROp + hasSideEffects |
| `src/bootstrap/ir_gen.zig` | `@pread/@pwrite/@lseek` isim→op eşleme |
| `src/bootstrap/ir_codegen.zig` | native x86-64 syscall emisyonu (ptr/len trap korumalı) |
| `src/bootstrap/ir_vm.zig` | VM `File.pread/pwrite/seek*` fail-closed |
| `src/bootstrap/c_backend.zig` | C POSIX `pread/pwrite/lseek` (+ Win `_lseeki64`) |
| `src/bootstrap/wasm_backend.zig` | wasm `-ENOSYS` (tutarlı) |
| `src/bootstrap/sema.zig` | arity tablosu (4/4/3) |
| `src/bootstrap/langref.zig` | builtin dokümantasyonu |
| `tests/backend_test.py` | `test_positional_io_pread_pwrite_lseek` |
| `ai/src/noema_v3/noema_v3_stream_ingest.lir` | **yeni**: streaming multi-shard ingest + `nv3_stream_shard_num_docs` |
| `ai/tests/noema_v3_14_stream_ingest.lir`(+`.expected`) | **yeni**: streaming regresyon testi |
| `ai/noema_v3_upload_trainer.lir` | SoA yolu streaming'e çevrildi (4 MiB cap kaldırıldı); **Adım 4:** `nv3_ut_read_file_whole` (kırpma yok, kısa okuma = hata), zarfta `corpus_bytes/ingest_flags/ingest_loss` |
| `ai/src/noema_v3/noema_v3_nv3g.lir` | **Adım 4:** `NV3_SYN_INIT_*` + 2× büyüme (`atoms/arena/ht/toks/docs_grow`, `atom_ensure`, `ht_find`, `ingest_free`, `scan_docs`, `tokenize_all`), `gh` 30 slot (`[26]` flags, `[27]` kayıp, `[28]` shift), checkpoint sürüm 2, `@lseek` boyut doğrulamalı loader, shift 31 |
| `ai/src/noema_v3/noema_v3_synth.lir` | **Adım 4:** trigram araması shift'i `gh[28]`'den okur |
| `ai/tests/noema_v3_15_dynamic_ingest_capacity.lir`(+`.expected`) | **yeni (Adım 4):** dinamik kapasite + v1/v2 format regresyonu (native, c) |
