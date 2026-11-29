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

---

## 6. 600 MB pretraining koşusu ve sınır/kırpma denetimi

**Soru (kullanıcı):** *600 MB pretraining veri seti ile eğitim yap; sonrasında eğitimde bir
sınır/kırpma var mı kontrol et.* Aşağıdaki her sayı bu host'ta gerçekten koşuldu
(Intel Xeon @ 2.60 GHz, Ice Lake-SP, 2 core, **3939 MB RAM, swap 0**, 21 GB disk).

### 6.1 Veri: 600 MB corpus nasıl üretildi (dürüst tanım)

Bu ortamda gerçek web ölçekli Türkçe veriye ulaşım yok (dış erişim: github.com,
codeload.github.com, api.github.com, registry.npmjs.org, pypi.org,
files.pythonhosted.org). Repodaki en büyük corpus 582 KB, trainer'ın locked
corpus'u **646 bayt / 6 doc**.

`ai/noema_v3/build_pretrain_corpus_at_scale.py` (yeni) repodaki **her Türkçe
cümleyi** toplar (prose corpuslar + corpus üreticilerin topic tabloları + tüm
markdown + LIR kaynaklarındaki Türkçe yorum/string), tekilleştirir ve
`<veriayrimi>` ayraçlı doc'lar hâlinde hedef boyuta kadar deterministik olarak
yazar:

| özellik | değer |
|---|---|
| havuz | **1989 benzersiz cümle, 177.488 B** (kaynak: 3 prose, 20 markdown, 40 lir) |
| hedef | 600.000.000 B |
| üretilen | **600.000.454 B, 1.015.129 doc**, tekrar eden doc **0**, 10,5 s |
| sha256 (ilk 16) | `b6546cd376993c0c` |
| tekrar oranı | havuzun **3381 katı** |

Yani çıktı **doc düzeyinde benzersiz, cümle düzeyinde tamamen tekrarlı**: her
cümle insan yazımı gerçek Türkçe, her doc taze bir kombinasyon. Bu ayrım
sonuçları okurken önemli — atom/n-gram istatistikleri **havuzla** sınırlı kalır
(`atoms=7318` her ölçekte aynı), ingest/streaming/shard/bellek davranışı ise
**bayt miktarıyla** ölçeklenir; 600 MB'lık bu corpus ikincisini ölçmek içindir.

`--parts N` seçeneği aynı deterministik akışı **doc sınırında** N dosyaya böler.
Bölme sonradan değil üretimde yapılır, çünkü 600 MB'ı bellekte yeniden bölmek bu
host'ta kendisi OOM-kill ile sonuçlanıyor (ölçüldü: naive `read_text().split()`
öldürüldü).

**Kendine-referans uyarısı ve sabitlenmiş havuz.** Üretici repoyu taradığı için
havuz repo durumuna bağlıdır: bu 600 MB koşusu **1989 cümle / 177.488 B** havuzla
üretilmişti; koşunun kendi rapor ve harness dosyaları (bu bölüm, `soa_deep_step.lir`
yorumları) repoya eklenince havuz **2034 cümle / 180.369 B**'ye çıktı. Yani
`b6546cd376993c0c` sha256'lı corpus yalnızca o repo durumunda tekrar
üretilebilir. Tekrar üretilebilirlik için havuz sabitlendi:
`ai/noema_v3/pretrain_pool_snapshot.txt` (2034 cümle) ve `--pool-file` seçeneği —
snapshot ile iki koşu bayt-bayt aynı çıktı (2 MB probu, sha256
`4bfe57f605ba5695`, `cmp` eşit). Ölçülen ölçek/sınır sonuçları 45 cümlelik havuz
farkından etkilenmez: doc başına ~591 B, doc sayısı 1.015.129, hedef bayt ve
bellek/süre davranışı aynı kalır. Script artık `--pool-file` verilmediğinde bu
bağımlılığı stderr'da uyarı olarak basıyor.

### 6.2 Tek koşu: 600 MB OOM-kill ile ölüyor (fail-closed değil)

```
/tmp/vw/upload_trainer  <  600.000.454 B corpus
→ exit=-9 (SIGKILL, OOM-killer)  wall=84.1 s  peak VmHWM=3066 MB  shard=0
```

Kök neden tek satır: `ai/noema_v3_upload_trainer.lir:255`

```
let main_buf = nv3_ut_read_file_whole(in_txt, len_box)
```

Adım 4 Faz C'nin `read_file_cap` → `read_file_whole` değişikliği **sessiz
kırpmayı** kaldırdı (doğru), ama corpus'un tamamını RAM'e okumaya devam ediyor.
SoA yolu (`nv3_stream_pack_shards`, satır 321) 1 MiB pencereyle akıyor ve
bellekten bağımsız; **grafik/NPG yolu ise `main_buf` üzerinden gidiyor** ve
RSS corpus boyutuyla doğrusal büyüyor:

| corpus | wall | peak RSS | MB RSS / MB corpus |
|---|---|---|---|
| 8 MB | 8,3 s | 52,8 MB | 6,6 |
| 64 MB | 69,8 s | 417,1 MB | 6,5 |
| 600 MB | **84,1 s → SIGKILL** | **3066 MB** | — (duvar) |

Ölçülen eğilim 600 MB için ~3,9 GB öngörüyordu; toplam RAM 3939 MB, swap 0.
**Bu bir kırpma değil, sessiz bir çökme:** ne `ok=0` zarfı ne hata kodu
üretiliyor, süreç kernel tarafından öldürülüyor ve 0 shard yazılıyor.

### 6.3 Parçalı koşu: 600 MB'ın tamamı kayıpsız işlendi

Corpus 8 × ~75 MB parçaya bölündü (doc sınırında, `--parts 8`) ve her parça
ayrı koşu olarak işlendi. **8/8 `exit=0`, `ok=1`:**

| parça | wall | peak RSS | topics | soa_docs | corpus_bytes | shard | SoA MB |
|---|---|---|---|---|---|---|---|
| part00 | 90,0 s | 489 MB | 126.666 | 126.666 | 75.000.485 | 72 | 454 |
| part01 | 96,0 s | 489 MB | 126.975 | 126.975 | 75.000.259 | 72 | 454 |
| part02 | 90,0 s | 489 MB | 126.890 | 126.890 | 75.000.519 | 72 | 454 |
| part03 | 87,0 s | 489 MB | 126.875 | 126.875 | 75.000.078 | 72 | 454 |
| part04 | 87,0 s | 489 MB | 126.821 | 126.821 | 75.000.527 | 72 | 454 |
| part05 | 90,0 s | 489 MB | 127.097 | 127.097 | 75.000.740 | 72 | 454 |
| part06 | 87,0 s | 489 MB | 126.902 | 126.902 | 75.000.468 | 72 | 454 |
| part07 | 90,0 s | 489 MB | 126.903 | 126.903 | 74.997.294 | 72 | 454 |
| **TOPLAM** | **717 s (12 dk)** | **489 MB** | **1.015.129** | **1.015.129** | **600.000.370** | **576** | **3633** |

| denetim | sonuç |
|---|---|
| doc kaybı | **0** (corpus 1.015.129 doc → `topics` 1.015.129 → `soa_docs` 1.015.129) |
| bayt kaybı | **0** (`corpus_bytes` toplamı = üretilen 600.000.370 B) |
| `ingest_loss` | **0** (8/8) · `ingest_flags=24` (8/8 aynı: büyüme bayrakları, kayıp değil) |
| `anti_verbatim_audit_ok` | **1** (8/8) |
| `atoms` | **7318** (8/8 aynı — havuzla sınırlı, corpus boyutuyla büyümez) |
| `npg_steps` | **16** (8/8 aynı — bkz. 6.4: veri miktarından bağımsız sabit) |
| SoA genişleme | **6,06×** (600 MB metin → 3633 MB SoA: stream 1×, prov 1×, weight 4× f32, reset 1/8×, docs.idx 32 B/doc) |

### 6.4 Asıl sınır: derin model eğitimi 600 MB'a hiç ulaşmıyor

**(a) Upload trainer'ın derin eğitimi sabit 768 bayt.**
`ai/noema_v3_upload_trainer.lir:350-359`:

```
let win_len: i64 = 48
let target_steps: i64 = 16
while st < target_steps {
    w_off = (st * 97) % (main_len - win_len - 1)
    ... nv3_ek_hnb_fwd_bwd(m, batch, 1)          // t_len = 48
        nv3_trainer_apply_grads(tr, 0.015, 2.0)  // lr sabit, clip 2.0
```

16 adım × 48 bayt = **768 bayt**. 8 parçada toplam **6144 bayt**, yani 600 MB'ın
**%0,001'i** derin model eğitimine girdi. `target_steps` ve `win_len` corpus
boyutuna, doc sayısına veya bayt sayısına bağlı değil; 8 MB'da da 64 MB'da da
600 MB'da da `npg_steps=16` ölçüldü. Isınma için
`checkpoints/noema_v3_promoted.npg3` yükleniyor (`let _warm = ...`, dönüş
değeri **kullanılmıyor**).

**(b) Gerçek shard hacmi üzerinde eğitim: bellek duvarı + süper-lineer maliyet.**
`ai/noema_v3/perf/soa_deep_step.lir` (yeni) tek bir `nv3_trainer_run_soa` adımını
(fwd+bwd+PreOpt) ölçüyor:

| shard | t_len | adım süresi | **ms/bayt** | peak RSS | logits tahsisi | sonuç |
|---|---|---|---|---|---|---|
| locked train_soa | 645 | 193 ms | 0,2995 | küçük | 1 MB | `ok=1 bpb=7.987905` |
| probe (400 KB corpus) | 392.001 | **347,1 s** | **0,8854** | **2421 MB** | 766 MB | `ok=1 read=670 accepted=670 rejected=0 bpb=7.987754` |
| 600 MB koşusunun shard_0'ı | 1.027.478 | — | — | **3504 MB → SIGKILL** | **2104 MB** | **exit=-9, 56 s** |

İki sonuç:

1. **Maliyet süper-lineer.** Bayt başına 0,30 ms → 0,89 ms (t_len 608× büyüyünce
   ~3×). 600 MB'lık tek pass bu katsayıyla `600e6 × 0,8854 ms ≈ 531.000 s`
   = **~147 saat (6 gün)**, ve katsayı büyümeye devam ettiği için bu **iyimser**.
2. **`logits = t_len × 256 × 8` materyalizasyonu 1 MiB shard'da 2,1 GB**
   (`noema_v3_trainer.lir:192`), toplam ~3,5 GB peak → swap'sız 3,9 GB host'ta
   OOM-kill. Yani **pack tarafının ürettiği shard'lar train tarafında
   yüklenemiyor**: `NV3_UT_STREAM_CHUNK = 1 MiB` (upload_trainer:21) ile
   `nv3_soa_load(dir, 1048576)` (trainer.lir:176) aynı sayıya ayarlı, ama ölçülen
   `stream.bin = 1.027.479 B` (chunk + sınırını aşan doc'un tamamı taşınıyor) ve
   bunun logits faturası host RAM'inin %54'ü.

**(c) Derin eğitim CLI'si 600 MB'ı hiç görmüyor.**
`ai/noema_v3_train_cli.lir:312-314` yolları sabit:
`ai/noema_v3/corpus_locked/{train,dev,test}_soa` = **646 B / 6 doc**. 576 shard'lık
3,6 GB SoA çıktısı hiçbir eğitim yolunda tüketilmiyor.

### 6.5 Sınır ve kırpma envanteri (kod kanıtlı)

| # | konum | sınır/kırpma | davranış | 600 MB'da ölçülen |
|---|---|---|---|---|
| 1 | `upload_trainer.lir:255` `read_file_whole` | corpus RAM'e tam okunur | **sessiz çökme (OOM-kill)** | peak 3066 MB → `exit=-9`, 0 shard |
| 2 | `upload_trainer.lir:350-359` | `target_steps=16`, `win_len=48` | sabit, veriye köre | **768 B/parça = %0,001** |
| 3 | `trainer.lir:176` `nv3_soa_load(dir, 1048576)` | shard başına 1 MiB | **fail-closed** (`soa.lir:86-89`: `total > max_bytes → return 0`) | 1.027.479 B shard sığdı (%98) |
| 4 | `trainer.lir:192` `logits = t_len*256*8` | bellek = 2048 B/bayt | **OOM-kill** | 392 KB→2421 MB ✓; 1 MiB→3504 MB ✗ |
| 5 | `preopt.lir:58-67` `nv3_preopt_clip_scale` | **global L2 gradyan kırpma** `max_norm=2.0` | `scale=max_norm/(gnorm+1e-12)`; NaN/Inf → `-1.0` | kırpma VAR (train_cli `lr, 2.0`; upload_trainer `0.015, 2.0`) |
| 6 | `trainer.lir:108-118` `apply_grads` | non-finite gradyan | gradyanlar sıfırlanır, **adım sessizce atlanır** (sayaç yok) | telemetri boşluğu |
| 7 | `upload_trainer.lir:181` | SHA-256 için 32 MiB cap | **fail-closed** ("never publish a digest computed over a prefix", giriş atlanır) | kök neden: artımlı `@sha256` yok |
| 8 | `upload_trainer.lir:272` | bridge scaffold 256 KiB cap | **sessiz kırpma** (`read_file_cap` ayırt edilemez) | kullanılmadı (`-`) |
| 9 | `stream_ingest.lir:131` | chunk'tan büyük doc | **fail-closed** `NV3_STREAM_ERR_DOC_TOO_LARGE` (doc bölünmez/kaybolmaz) | 0 olay |
| 10 | `stream_ingest.lir:107-110` | `@mkdir` tek seviye, `_mkroot` dönüşü kontrolsüz | hata **`NV3_STREAM_ERR_PACK(4)`** olarak görünür (yanıltıcı teşhis; veri kaybı yok) | ölçüldü: iç içe `out_soa` yolunda 5/8 parça `exit=1`, `ok=0` |
| 11 | `NV3_UT_STREAM_CHUNK=1 MiB` ↔ #3 | pack/train eşleşmesi kırılgan | doc taşması 21 KB'ı aşarsa shard **eğitilemez** | pay sadece %2 |
| 12 | `train_cli.lir:312-314` | sabit `corpus_locked` yolları | büyük SoA çıktısı tüketilmez | 646 B / 6 doc |
| 13 | `ek_hnb.lir:8,42` | `NV3_VOCAB_UTF8=256`, `NV3_NUM_SLICES=30`, 8828 param | model kapasitesi veriyle ölçeklenmez | 8/8 aynı |
| 14 | grafik sözlüğü | `atoms=7318` | **havuzla** sınırlı, corpus boyutuyla değil | 8/8 aynı |
| 15 | VM backend | 1 GiB heap penceresi (`@free` geri almaz) | 1500 doc OK / 2000 doc OOM | native kullanıldı |
| 16 | `build_large_pretrain_corpus.py` | `MAX_TOPIC_BYTES=10_000` | doc üretiminde kırpma | yeni üreticide yok (doc ~591 B) |

**Kırpma var mı? Üç ayrı cevap:**
*Veri girişinde* hayır — 1.015.129 doc'un ve 600.000.370 baytın **tamamı** işlendi,
`ingest_loss=0`, tavan aşımları fail-closed. *Model eğitiminde* evet, hem de sert:
sabit 16 × 48 bayt pencere, 1 MiB shard tavanı, shard başına 2,1 GB logits ve
600 MB için ~147 saatlik süper-lineer maliyet. *Bellek sınırında* ise kırpma değil
**sessiz çökme** var: `read_file_whole` + swap'sız 3,9 GB → OOM-kill, zarf/exit
kodu üretmeden.

### 6.6 Ölçek merdiveni (ne kadarı gerçekten mümkün)

| hedef | durum | kanıt |
|---|---|---|
| 600 MB → SoA shard (ingest) | **✓ yapıldı, kayıpsız** | 8/8 `ok=1`, 576 shard, 3633 MB, 12 dk, 489 MB RSS |
| 600 MB → grafik/n-gram istatistikleri | **✓ yapıldı** | `forbidden_4grams≈1,19 M/parça`, `trigrams≈598 k/parça` |
| 600 MB → derin NPG-v3 eğitimi | **✗ 6144 B girdi** | `target_steps=16 × win_len=48` |
| 600 MB → shard'lar üzerinde derin eğitim | **✗ imkânsız (bu host)** | 1 MiB shard OOM-kill; tam pass ~147 saat |
| ≤ 392 KB shard → derin eğitim | **✓ çalışıyor** | 347 s, 2421 MB, `ok=1 bpb=7.987754` |

### 6.7 Sırayla öneriler (hepsi ölçülmüş sınırlara dayanıyor)

1. **`target_steps`/`win_len`'i veriye bağla** (argv veya corpus boyutundan
   türetilen) — 600 MB'ın %0,001'i yerine gerçek bir pretraining pass'ı. En
   yüksek değer/en düşük risk: pencere ve adım sayısı zaten parametrik, sadece
   sabitlenmiş.
2. **logits'i chunk'la** (`trainer.lir:192`): 2 GB'lık tek tahsis yerine
   32-64 KiB'lık dilimler hâlinde fwd/bwd. 1 MiB shard'ı eğitilebilir yapar ve
   600 MB'ın önündeki bellek duvarını kaldırır.
3. **`read_file_whole` yerine streaming grafik ingest** (6.2): SoA yolu zaten
   akıyor; grafik yolu da `@pread` pencereleriyle akarsa 600 MB tek koşuda
   çalışır (RSS ~chunk).
4. **`_mkroot` dönüşünü kontrol et** (6.5 #10) ve gerçek hata kodunu döndür:
   `NV3_STREAM_ERR_MKDIR`. Yanıltıcı `PACK(4)` teşhisi bu koşuda 5 parçayı
   çöpe attı.
5. **Gradyan kırpma/adım atlama telemetrisi** (6.5 #5-6): `clipped_steps`,
   `skipped_nonfinite_steps` sayaçları zarfa eklensin; şu an bir adımın
   atlandığını dışarıdan görmek imkânsız.
6. **Artımlı `@sha256`** (6.5 #7): 32 MiB cap'in kök nedeni, Bölüm 4'te de açık iş.

### 6.8 Tekrar üretim

```
# 1. corpus (deterministik; --parts N doc sınırında böler)
python3 ai/noema_v3/build_pretrain_corpus_at_scale.py \
    --pool-file ai/noema_v3/pretrain_pool_snapshot.txt \
    --out /tmp/parts/corpus.tr.txt --target-bytes 600000000 --parts 8

# 2. pretraining (parça başına; stdin: in_txt bridge out_npg3 out_nv3g progress out_soa)
./zig-out/bin/lir build -O2 ai/noema_v3_upload_trainer.lir --backend=native -o /tmp/ut
printf '%s\n' /tmp/parts/corpus.tr.part00.txt - /tmp/p0.npg3 /tmp/p0.nv3g - /tmp/soa0 \
  | /tmp/ut        # out_soa'nın ÜST dizini önceden var olmalı (bkz. 6.5 #10)

# 3. derin adım maliyeti (shard başına fwd+bwd+PreOpt)
./zig-out/bin/lir build ai/noema_v3/perf/soa_deep_step.lir -O2 --backend=native -o /tmp/sds
/tmp/sds /tmp/soa0/shard_0 1     # SOA_BYTE_STEPS * 2048 = istenen logits baytı
```

## 7. İki üretim düzeltmesi: corpus'a bağlı adım bütçesi + dilimli logits (2026-11-29)

Bölüm 6.5 iki sert duvar saymıştı: (#2) derin eğitim corpus boyutundan bağımsız
`target_steps=16 × win_len=48` = **768 bayt** ile sınırlıydı ve (#4) `nv3_trainer_run_soa`
logits'i tek blokta `t_len × 256 × 8` bayt olarak ayırdığı için 1 MiB shard ~2,1 GB
isteyip sessizce OOM-kill oluyordu. İkisi de üretim kodunda düzeltildi ve ölçüldü.
Bu bölüm yalnız gerçek ölçüm içeriyor; tahmin olan her yer "doğrulanmadı" diye işaretli.

### 7.1 Kod düzeyinde ne değişti

| Dosya | Değişiklik | Geriye uyum |
|---|---|---|
| `ai/src/noema_v3/noema_v3_ek_hnb.lir` | `nv3_ek_hnb_fwd_bwd_acc(m, batch, do_backward, zero_grads)` eklendi; gradyan sıfırlama `zero_grads`'e bağlandı | `nv3_ek_hnb_fwd_bwd` artık `zero_grads=1` ile çağıran ince bir sarmalayıcı → eski davranış bit-özdeş |
| `ai/src/noema_v3/noema_v3_trainer.lir` | `nv3_trainer_apply_grads_tele(..., tele: *f64)` — kırpma telemetrisi (4 × f64) | `nv3_trainer_apply_grads` sarmalayıcı, `tele = 0 as *f64`; dönüş değeri semantiği değişmedi (`scale_mt.lir:483` hâlâ `!= 1` kontrol ediyor) |
| `ai/src/noema_v3/noema_v3_trainer.lir` | `nv3_trainer_run_soa_chunked(...)` + `Nv3ChunkCtl { chunk_rows, step_per_chunk, max_rows, stats, tele }` | `nv3_trainer_run_soa` olduğu gibi duruyor; `soa_deep_step` legacy modu aynı sayıları basıyor |
| `ai/noema_v3_upload_trainer.lir` | Paketlenen shard'ları **geri okuyan** derin pass; `win_len`/`target_steps` corpus'a bağlı; stdin 7./8. opsiyonel satır; 420 s duvar-saati muhafızı; 18 yeni transkript anahtarı | 6 satır gönderen mevcut çağıran (`server.mjs:739`) değişmeden çalışıyor; `nv3_ut_next_line` giriş tükenince `""` döndüğü için eksik satır = varsayılan |
| `ai/noema_v3/perf/soa_deep_step.lir` | `[chunk_rows] [step_per_chunk] [max_rows]` argümanları + dilim/kırpma telemetrisi | Argümansız çağrı legacy yolu koşuyor |

İki tasarım notu dürüstlük açısından önemli:

- **Dilimleme bağlamı kısaltır.** Her dilim kendi nedensel bağlamına sahip (ilk satırında
  reset zorunlu), yani model shard'ın tamamı yerine en çok `chunk_rows` bayt geçmiş görür.
  Bu, sınırsız bağlam yerine sınırlı bellek seçen bilinçli bir ödünleşim.
- **Adım modu bpb telemetrisini belirler.** `step_per_chunk=1` her dilimde bir optimizasyon
  adımı atar (shard içinde öğrenme görünür); `step_per_chunk=0` dilimleri `m.grads` içinde
  biriktirip tek adım atar (`run_soa`'nın "shard başına bir derin adım" şekli korunur).
  Birikim, çekirdekteki `dwp[idx] = dwp[idx] + …` yazımı sayesinde matematiksel olarak
  gerçek bir mini-batch'tir (`noema_v3_kernels.lir:181`).

### 7.2 Eşdeğerlik kapısı: regresyon yok

| Koşu | Sonuç |
|---|---|
| Legacy, locked `train_soa` (645 satır) | `SOA_BPB=7.987905` — değişiklik öncesi referansla **bit-özdeş** |
| `chunk_rows=4096 ≥ t_len` → tek dilim | `SOA_BPB=7.987905`, `SOA_SLICES=1`, `SOA_ROWS_UNTRAINED=0` — **bit-özdeş** |
| `chunk_rows=32, step_per_chunk=0` (21 dilim, birikimli) | merged `SOA_BPB=7.98785` vs `7.987905`; fark 5,5e-5 ve tamamı 21 dilim sınırında kısalan bağlamdan |
| Üretim corpus'u (19.620 B), HEAD binary vs yeni binary | Mevcut **tüm** anahtarlar birebir aynı (`ok, topics, atoms, bigrams, trigrams, forbidden_*, soa_docs, corpus_bytes, ingest_loss, anti_verbatim_audit_ok, probe_emitted_bytes`); yalnız `npg_steps` 16→80 ve yeni `deep_*`/`window_*` anahtarları eklendi |
| `noema_v3_train_cli` `/tmp/gate.npg3 20 8` (36 optimizasyon adımı, hepsi artık `_tele` sarmalayıcısından geçiyor) | `train_bpb_init=7.987905 train_bpb_final=5.959565`, `dev 7.983638 → 6.11168`, `test 7.983105 → **6.083383**`, `q5_heldout_bpb=6.083383`, `all_splits_bpb_improved=1`, `q_gate_pass=1`, `trained_steps=36` — §10.3'teki kayıtlı referansla **bit-özdeş** |
| `trainer.lir`/`ek_hnb.lir`'i içe aktaran 6 downstream binary | `train_cli`, `promote_cli`, `infer_cli`, `phase9_bench_cli`, `chat_backend`, `scale_mt` — hepsi `-O2 --backend=native` ile temiz derlendi |
| Kapılar | `zig build test` exit=0 · `ai/run_tests.py` **222/222** |

Kırpma telemetrisi ilk adımda bile boş dönmedi: locked shard'da
`SOA_GRAD_NORM_SQ=355002.82`, `SOA_CLIP_SCALE=0.003357` → **ilk adım ~298× kırpılmış**.
Bu, 6.5 #5'in sayısal kanıtı: kırpma hep vardı, sadece görünmüyordu.

### 7.3 Duvar kalktı mı: gerçek 1 MiB shard üzerinde önce/sonra

Denek, 8 MB kanıt koşusunun kendi ürettiği `shard_0` (`stream.bin = 1.026.688 B`),
yani üretim hattından çıkan gerçek bir shard.

| Yol | Çıkış | Süre | Tepe RSS | Logits | Eğitilen satır | bpb ilk → son |
|---|---|---|---|---|---|---|
| Legacy (dilimsiz, `nv3_trainer_run_soa`) | **`EXIT=-9` OOM-kill** | 54,5 s | **3773,3 MB** | 2005 MiB istendi | 0 | — |
| Dilimli (`chunk_rows=32`, bütçe yok) | **`EXIT=0 OK`** | 811,9 s | 1346,8 MB | **65536 B** | **1.026.687 (tamamı, `ROWS_UNTRAINED=0`)** | **7,989165 → 2,329877** |

32084 dilim, 32084 optimizasyon adımı, `SOA_BAD_SLICES=0`, `SOA_SKIPPED_NONFINITE_STEPS=0`,
`SOA_CLIPPED_STEPS=32084` (hepsi kırpıldı), merged bpb 3,303695.
**1 MiB shard artık eğitilebilir**; 6.5 #4'teki duvar kalktı.

**Dürüst düzeltme:** 6.5 #4 bu duvarı yalnız logits'e bağlamıştı. Ölçüm iki bileşen
gösteriyor: 2005 MiB logits **+** satır başına ~1,08 KB çağrı-başı bellek tutulması
(1 MiB shard için ~1,1 GB) ≈ 3,1 GB → ölçülen 3773,3 MB tepe. Yani duvarın yarısı
logits değildi ve dilimleme ikisini birden küçülttüğü için işe yaradı (bkz. 7.4).

### 7.4 Yeni bulgu: çağrı başına ~1,08 KB/satır kalıcı bellek (mevcut yolda, düzeltilmedi)

Dilimli koşunun tepesi 64 KiB'lık dilime rağmen 1346,8 MB oldu. Sebep dilimleme değil:
tutulma `nv3_ek_hnb_fwd_bwd` **çağrı sayısı** ile lineer büyüyor ve legacy yolda da var.

| Ölçüm | Dilim/çağrı sayısı | Tepe RSS | Çağrı başına |
|---|---|---|---|
| Legacy, locked shard, `steps=1` | 1 | 4,8 MB | — |
| Legacy, locked shard, `steps=50` | 50 | 38,2 MB | **696 KB** (645 satır → 1,08 KB/satır) |
| Legacy, locked shard, `steps=64` | 64 | 47,7 MB | 683 KB |
| Dilimli, 19 KB shard, `chunk=32` | 512 | 22,6 MB | 45,1 KB (32 satır → 1,41 KB/satır) |
| 8 MB koşu, tavan 512 KiB satır | 16384 | 717,1 MB | 44,8 KB |
| 8 MB koşu, tavan 192 KiB satır (gönderilen) | 6144 | 295,4 MB | 49,2 KB |
| Dilimli, 1 MiB shard, `chunk=32` | 32084 | 1346,8 MB | 43,0 KB |

Tutulma dilim boyutuyla da ölçekleniyor: aynı 16384 satırlık bütçede `chunk=256` →
315 KB/dilim, `chunk=2048` → 3200 KB/dilim. Yani maliyet ≈ satır × ~1,08-1,56 KB,
çağrı başına.

**Kök neden bulunamadı (doğrulanmadı).** `nv3_ek_hnb_fwd_bwd_acc` gövdesi ad düzeyinde
dengeli: 33 `@malloc`, 33 `@free`, malloc edilip free edilmemiş tek isim yok. İki aday
kalıyor ve ikisi de bu oturumda test edilmedi: (a) callee'lerden birinde koşullu atlanan
bir `@free`, (b) freestanding native slab allocator'ın (`__lir_malloc`/`__lir_free`,
`region_dir`, `FREED_MMAP`, `free_ring_cursor`) serbest blokları yeniden kullanmaması.
Sonuç ne olursa olsun pratik etki aynı: **uzun eğitim koşuları dilimlemeyle bile RSS'i
sınırsız büyütür** — 32084 dilim 1,3 GB, 100 bin dilim ~4 GB olur ve bu makinede
(3939 MB RAM, swap 0) OOM-kill'e gider. Bir sonraki düzeltme sırası bu.

### 7.5 8 MB kanıt koşusu (istenen küçük kanıt)

Corpus: `build_pretrain_corpus_at_scale.py --target-bytes 8388608 --seed 20261129
--pool-file ai/noema_v3/pretrain_pool_snapshot.txt` → **8.389.289 B, doc=14217,
tekrar eden doc=0, sha256 `8bb23e850a13dfa2…`**, havuz 2034 benzersiz cümle (47× tekrar).
Koşu: üretim protokolü, yani **6 satırlık stdin ve hiçbir override yok**.

| Ölçülen | Değer |
|---|---|
| Çıkış / süre / tepe RSS | `ok=1`, `EXIT=0`, **314,2 s**, 295,4 MB |
| **Veri kaybı** | `soa_docs=14217` = üretilen doc; `corpus_bytes=8389289` = üretilen bayt; `ingest_loss=0`; 9 shard paketlendi |
| **Öğrenme (bpb düşüşü)** | `deep_bpb_first=5,895405` → `deep_bpb_last=3,679731` |
| **Kırpma telemetrisi** | `deep_clipped_steps=6144` / `deep_optimizer_steps=6144` (hepsi kırpıldı), `deep_skipped_nonfinite_steps=0`, son adım `grad_norm_sq=21714,28`, `clip_scale=0,013572` |
| Dilimleme | `deep_chunk_rows=32`, `deep_logits_bytes=65536` (64 KiB), `deep_slices=6144`, `deep_bad_shards=0` |
| Dürüst bütçe muhasebesi | `deep_bytes=196608` = corpus'un **%2,34'ü**; `deep_rows_untrained=830079`; `deep_deadline_stop=0` |
| Pencere yolu | `window_bytes` 768 → **16384** (21×); `win_len=256`, `window_steps=64` |
| Model yolu | `npg_steps=6208` (6144 derin + 64 pencere), eskiden 16 |

Eski durumla karşılaştırma: aynı corpus'ta derin eğitime giren bayt **768 → 196.608 (256×)**,
optimizasyon adımı **16 → 6208 (388×)**, ve bunların hepsi transkriptte doğrulanabilir.

### 7.6 Ölçümün değiştirdiği karar: zaman-aşımı kalibrasyonu

İlk kalibrasyon tavanı 512 KiB satırdı ve 8 MB koşusu **1104,3 s** sürdü (tepe 717,1 MB,
`deep_bpb 5,895405 → 3,630165`, 16384 adım). Bu, `server.mjs`'in varsayılan
`TRAIN_TIMEOUT_MS = 600000` değerini **aşıyor**: üretim işi kendi zaman aşımıyla
ölürdü. Tavan bu yüzden ölçüme göre 192 KiB satıra indirildi ve 420 s'lik bir
duvar-saati muhafızı eklendi (`NV3_UT_DEEP_DEADLINE_MS`); muhafız shard sınırında
çalışır, koşan bir dilimi kesmez ve stdin 7. satırı ile bütçe elle verildiğinde
devre dışı kalır (bilinçli override'ı engellememek için).

Satır maliyeti sabit değil, bu da kalibrasyonun neden en kötü ölçüme dayandığını gösteriyor:

| Bağlam | ms/satır |
|---|---|
| 19 KB corpus, warm-start, süreç içi | 0,78-0,81 |
| 8 MB corpus, warm-start, süreç içi (717 MB grafik bellekte) | **2,10** |
| 19 KB shard, taze init, standalone | 0,30 |
| Aynı 1024 satır: taze init standalone / warm-start süreç içi | 292 ms / ~800 ms → **2,7×** |

Warm-start ile taze init arasındaki 2,7× farkın mekanizması **izole edilmedi**
(adaylar: değer aralığına duyarlı `nv3_exp`/`nv3_log` yakınsaması, denormal sayılar,
süreç içi önbellek baskısı). Rapor uydurma sebep yazmıyor; sayıyı olduğu gibi veriyor.

### 7.7 Dilim boyutu seçimi: ölçüm

Aynı 16384 satırlık bütçe, 19.008 satırlık shard, taze init:

| `chunk_rows` | Logits dilimi | Dilim | Süre | Tepe RSS | `bpb_first → bpb_last` |
|---|---|---|---|---|---|
| **32 (gönderilen)** | **64 KiB** | 512 | 4,9 s | 22,6 MB | 8,003991 → **3,117230** |
| 256 | 512 KiB | 64 | 4,6 s | 20,2 MB | 7,981398 → 4,799599 |
| 2048 | 4 MiB | 8 | 5,5 s | 29,0 MB | 7,987388 → 7,595906 |
| 0 = legacy, bütçesiz (19008 satır) | 38,9 MB | 1 | 6,4 s | 118,4 MB | 7,988106 (tek adım) |

İki sonuç: (1) sabit satır bütçesinde dilim boyutu duvar saatini neredeyse
değiştirmiyor (4,6-5,5 s), yani küçük dilimlerin hız bedeli yok; (2) bpb'yi belirleyen
şey **adım sayısı** — 512 adım 3,117'ye inerken 8 adım 7,596'da kalıyor. Küçük dilim
aynı bütçeden daha çok adım çıkarıyor ve tepe RSS'i düz tutuyor. Bu yüzden varsayılan
32 satır = 65536 B, yani onaylanan 32-64 KiB aralığının üst sınırı.

### 7.8 Ne kaldı (dürüst kapanış)

1. **600 MB'ın tamamı hâlâ eğitilmiyor.** Gönderilen tavan 192 KiB satır = 600 MB'ın
   %0,03'ü. Tam derin pass ~147 saat (6.4) ve 7.4'teki çağrı-başı tutulma eklenince
   tek süreçte bellek olarak da mümkün değil.
2. **Çağrı başına ~1,08 KB/satır tutulmanın kök nedeni bulunmadı** (7.4). En yüksek
   öncelikli kalan iş bu; dilimleme duvarı kaldırdı ama sızıntıyı kaldırmadı.
3. `deep_shards=1`: bütçe ilk shard içinde tükendiği için 9 shard'ın 8'i hiç okunmadı.
   Bütçe shard'lar arasında döndürülmüyor (round-robin değil).
4. 6.5 #1 (`read_file_whole`, corpus tam RAM'e) ve 6.5 #3 (`nv3_soa_load` 1 MiB tavanı)
   olduğu gibi duruyor: 8 MB koşusunun 295 MB tepesi hâlâ corpus'un belleğe
   alınmasından geliyor.
5. `promoted.npg3` warm-start'ının dönüş değeri hâlâ kullanılmıyor (`let _warm = …`);
   yüklenemezse koşu sessizce taze init ile devam ediyor.

### 7.9 Tekrar üretim

```bash
export PATH=/tmp/zigbin:$PATH          # ziglang 0.13.0
./zig-out/bin/lir build -O2 ai/noema_v3/perf/soa_deep_step.lir --backend=native -o /tmp/sds
./zig-out/bin/lir build -O2 ai/noema_v3_upload_trainer.lir   --backend=native -o /tmp/ut

# Kapı 1 — bit-özdeşlik (beklenen: SOA_BPB=7.987905, iki yolda da)
/tmp/sds ai/noema_v3/corpus_locked/train_soa 1                # legacy
/tmp/sds ai/noema_v3/corpus_locked/train_soa 1 4096 1         # tek dilim

# Kapı 2 — 1 MiB shard'da duvar (legacy ölür, dilimli yaşar)
python3 ai/noema_v3/build_pretrain_corpus_at_scale.py --target-bytes 8388608 --seed 20261129 \
    --pool-file ai/noema_v3/pretrain_pool_snapshot.txt --out /tmp/corpus8mb.txt
mkdir -p /tmp/p8/soa
printf '%s\n' /tmp/corpus8mb.txt ai/noema_v3/prod_bridge_scaffold.tr.txt \
    /tmp/p8/o.npg3 /tmp/p8/o.nv3g /tmp/p8/prog.bin /tmp/p8/soa | /tmp/ut
/tmp/sds /tmp/p8/soa/shard_0 1                                # EXIT=-9, tepe ~3773 MB
/tmp/sds /tmp/p8/soa/shard_0 1 32 1 0                         # EXIT=0, ~812 s, bpb 7,989 -> 2,330

# Kapı 3 — çağrı başına tutulma (beklenen: 4,8 / 38,2 / 47,7 MB)
/tmp/sds ai/noema_v3/corpus_locked/train_soa 1
/tmp/sds ai/noema_v3/corpus_locked/train_soa 50
/tmp/sds ai/noema_v3/corpus_locked/train_soa 64               # harness 64 adımda sınırlı
```
