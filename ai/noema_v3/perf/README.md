# `ai/noema_v3/perf/` — kernel-shape microbenches

These are **not** part of `ai/run_tests.py` (that suite only discovers
`ai/tests/*.lir`), so adding a file here never changes the 222-test count.
Each file is self-checking: it prints a numeric result *and* returns non-zero
if the property it pins is violated.

## `linear_bwd_shape.lir`

```
./zig-out/bin/lir run ai/noema_v3/perf/linear_bwd_shape.lir --backend=native
```

Compares two spellings of the `nv3_linear_backward` inner loop — reaching the
destination buffers through a struct field (`grad.dw[idx]`) versus through
pointers bound once per call (`let dwp = grad.dw`) — and prints:

| key | meaning |
| --- | --- |
| `SHAPE_MISMATCH` | elements whose f64 value differs between the two shapes. Must be `0`. |
| `SHAPE_CELLS_COMPARED` | how many `dw` + `dx` + `db` cells that covers (3340 here) |
| `SHAPE_MS_STRUCT` / `SHAPE_MS_HOISTED` | 5 alternating rounds of 300 calls each |
| `SHAPE_RATIO` | struct ÷ hoisted, higher is better |
| `SHAPE_RESULT` | `OK` / `FAIL` (exit code 1 on FAIL) |

### Recorded on this host (Intel Xeon @ 2.60 GHz, Ice Lake-SP, 2 cores)

| backend | `SHAPE_RATIO` | `SHAPE_MISMATCH` |
| --- | --- | --- |
| native | 1.34 – 1.41 (1.406 / 1.382 / 1.387 in the first session, 1.338 in a later one) | 0 |
| c | 2.707 | 0 |

The spread across sessions is wider than within one, so treat anything under
~5% as noise and only act on a gap that survives several paired rounds — the
rejected optimizer change below was judged on 6-round paired medians of the
training binary's own counter for exactly that reason.

Absolute numbers move with machine load; the ratio and the zero mismatch are
the parts that are meant to be stable. Timings are wall-clock and single-run
variance on this host is roughly ±10%, so re-measure with at least three runs
before drawing a conclusion from a small delta.

## Why `linear_bwd_shape.lir` exists

The 2026-11 profile of the training step put `nv3_linear_backward` at 29.27 ms,
the largest single kernel. The first hypothesis was "the scalar f64 loops need
SSE2". Disassembly of an isolated copy of the loop said otherwise:

```
hot inner loop body: 496 instructions per 4 output elements
  spill stores + reloads   170   34%
  heap-bounds ladders       96   19%   (24x cmp lo/hi + jb/ja)
  FP incl. GPR<->xmm movq   64   13%
  duplicate loads           31    6%
  real FP work (mulsd/addsd) 16    3%
```

Packing the 16 scalar FP ops into 8 packed ones would have moved ~1.6% of the
loop. The cost is in *addressing*: one checked element access cost 20
instructions where 7 suffice (`cmp/jae` length check, `lea (base,idx,8)`, two
heap-range compares, `mov (%rax),%dst`).

`emitFoldedMemAccess` in `src/bootstrap/ir_codegen.zig` already emits that
cheap form, but it is keyed on `vreg_fold_base[addr]` — a *stable base vreg*.
With `grad.dw[idx]` the base is re-loaded from the struct's stack slot at every
access (the disassembly shows `mov 0x8(%rsi),%rax` twice in a row, into two
different slots), so the base is redefined inside the fold window, the fold
refuses, and the generic spilling path runs instead. Binding the pointer once
gives the fold a stable base and the loop shrinks from 496 to 418 instructions
with heap compares down from 48 to 32.

## `linear_bwd_shape`: things measured and rejected

* **Unroll factor.** With the same kernel, 2x unrolling is the fastest shape
  (`0.835x` of 4x) and 8x is the slowest (`1.287x`) — more unrolling means more
  simultaneously live values, and this loop already exceeds the 15 usable GPRs,
  so extra unroll depth converts directly into spill traffic. Rejected anyway:
  changing the unroll factor changes the number of independent accumulators and
  therefore the FP summation order, so it is *not* bit-identical, and the locked
  training artefacts (`noema_v3_locked.npg3`, `reports/phase5_*`) would all have
  to be regenerated. Reducing live values without changing the FP tree (binding
  each `g_q` immediately before its two uses instead of all four up front) was
  tried and measured at `0.988x` — inside the noise, not worth the churn.
* **The same hoist in `noema_v3_preopt.lir` and `noema_v3_khg.lir`.** Applied,
  measured end-to-end on the training CLI, and reverted. Five-round paired
  medians against the pre-change binary: kernels only `0.859x`, kernels + haib
  `0.828x`, + preopt `0.888x`, + khg `0.989x`. Both extra files made it slower,
  most likely because each additional bound pointer is another value live across
  the whole function. All four variants produced bit-identical training output,
  so this was purely a speed decision.

## Follow-up for the compiler (address fold)

The source-level hoist is a workaround. The durable fix is to teach the address
fold that a base loaded from a struct field slot is still a stable base when the
field is never assigned in the function — then `grad.dw[idx]` folds on its own
and kernel authors do not have to know that it matters. That belongs in
`src/bootstrap/ir_codegen.zig` next to `vreg_fold_base`, and this file is the
regression harness for it: after such a change `SHAPE_RATIO` should approach 1.0
*because the struct form got faster*, not because the hoisted form regressed.

## Measured and rejected: field-load CSE in the optimizer (2026-11-29)

The follow-up above asks for a compiler-side fix so that `grad.dw[idx]` folds
without the source-level hoist. It was implemented, measured, and **not
shipped**. Recorded here because the result is not what either the diagnosis or
the microbenchmark predicted, and because the two hypotheses for it were both
tested and ruled out.

### What the IR actually contains

`lir ir` on a minimal `g.dw[i] = g.dw[i] + dy[i]` loop (struct field, not a
hoisted pointer):

```
B1:  v7  = *(v56 + 8)      ; load the dw field
     v10 = *(v56 + 8)      ; load the SAME field again, no store in between
B2:  v17 = shl v58, v16
     v18 = add v10, v17    ; read address
     v19 = *v18
B4:  v37 = add v7, v17     ; write address - recomputed from the second copy
     *v37 = v30
```

Two loads of one address in one basic block with nothing that can write between
them, and the address arithmetic duplicated with them. `localConstantFoldAndLVN`
numbered every arithmetic op but no load at all, so nothing caught it.

### What was implemented

Load CSE inside `localConstantFoldAndLVN`: key `(op, base vreg, field_offset,
unchecked_access)`, table cleared at every block, dropped entirely by any op
where `hasSideEffects()` is true except the loads themselves (that set includes
`store_local`, which matters because a `field_access` can read a frame slot
reached through `addr_of`), and entries invalidated when the base or the loaded
vreg is redefined, since later runs of the pass are out of SSA.

It works, and it is sound. With it the IR becomes `v7 = *(v56+8)` once, B2
computes `v18 = add v7, v17`, and B4 stores through the *same* `v18`. On the
microbench above the struct shape went 8.0 -> 6.9 ms (`0.858x` over 6 paired
samples), its hot loop 496 -> 446 instructions with heap compares 48 -> 40, and
the training binary got 4 KB smaller. Every gate passed with the change in
place: `zig build test` exit 0, `ai/run_tests.py` 222/222, `run_c.py` 11/11
against `expected.txt`, and the training CLI byte-identical output in all four
compiler/source combinations.

### Why it was still rejected

Measured on the workload that matters, with the binary's own `q6_compute_cost_ms`
counter (wall clock on this host varies ~10%; q6 tracks it to within a few ms)
over 6 paired rounds:

| configuration | q6 median | ratio |
| --- | --- | --- |
| **A: shipped compiler + hoisted kernels (= `368d0cc`)** | **5304.5** | **1.000** |
| B: load-CSE compiler + hoisted kernels | 5847.0 | 1.102 |
| C: load-CSE compiler + plain (unhoisted) kernels | 5651.0 | 1.065 |

No combination containing the change beats the shipped state, so it cannot even
replace the source hoists. `bench/rust_compare` was re-run back-to-back with the
two compiler binaries (13 interleaved rounds each): 9 of 11 workloads got slower
and the geomean of LIR ms is `1.021`. The `LIR/gcc` geomean appeared to improve
(0.867 -> 0.854) only because the reference C binaries drifted between the two
invocations - the same environmental effect that makes recorded ratios
unreliable, so the per-workload LIR ms ratio is the number to trust.

Both available explanations were tested and neither holds:

* **Table eviction.** Loads sharing the 128-entry `expr_table` could crowd out
  arithmetic keys. Giving loads their own 64-entry table changed nothing: the
  training regression stayed at `1.142` on wall clock, and the produced binary
  was the same size.
* **Fixpoint iterations.** Reporting `changed = true` could push the 8-round SSA
  loop and the 4-round post loop into extra iterations where other passes make
  worse decisions. Emitting the rewrite without reporting `changed` also changed
  nothing (`1.101`, identical binary size).

So the transformation is locally correct and globally negative on a large
program: the code gets *smaller* and runs *slower*. That points at register
allocation - one value whose live range now spans the bounds-check blocks
instead of two short-lived values - which is the same mechanism as the open
roadmap item on spill-victim interval length. It should be revisited together
with that item, not on its own, and judged with the q6 harness rather than wall
clock. The source-level hoist stays.

### Reproduction

```
struct G { dx: *f64  dw: *f64 }        // one field per line in real files

fn acc(dy: *f64, g_in: G, n: i64) {
    var g = g_in
    var i: i64 = 0
    while i < n {
        g.dw[i] = g.dw[i] + dy[i]
        i = i + 1
    }
    g.dx[0] = g.dw[0]
}
```

`./zig-out/bin/lir ir <that file>` shows the duplicate `*(v56 + 8)` pair in the
loop head; that is the shape any future attempt should start from.

## `softmax_ce_fusion.lir`

```
./zig-out/bin/lir run ai/noema_v3/perf/softmax_ce_fusion.lir --backend=native
```

Compares `nv3_softmax_ce_forward` followed by `nv3_softmax_ce_backward` against
the fused `nv3_softmax_ce_fwd_bwd` on the training shape (645 rows x 256 vocab,
every third row weighted 0 so the skip path runs too):

| key | meaning |
| --- | --- |
| `FUSE_MISMATCH` | 1 if the returned losses differ, plus one per differing `dlogits` cell. Must be `0`. |
| `FUSE_CELLS_COMPARED` | `rows*vocab + 1` = 165121 |
| `FUSE_LOSS` | the loss both paths agree on |
| `FUSE_MS_SEPARATE` / `FUSE_MS_FUSED` | 7 alternating rounds of 30 calls |
| `FUSE_RATIO` | separate ÷ fused, higher is better |
| `FUSE_RESULT` | `OK` / `FAIL` (exit code 1 on FAIL) |

### Recorded on this host

| backend | `FUSE_RATIO` | `FUSE_MISMATCH` |
| --- | --- | --- |
| native | 1.857 / 1.878 / 1.879 (three runs) | 0 |
| c | **0.909** | 0 |

The native win is large and the C result is a genuine regression, and both are
expected: the separate backward recomputes a whole max pass and a whole
256-term `nv3_exp` pass per row before it can normalise, and the native backend
does not remove that duplication, while `zig cc -O2` largely does. The fused
kernel additionally pays a scratch allocation and a free, which is what is left
once a C compiler has already folded the recomputation away. Training runs on
`--backend=native`, and correctness is identical on all three backends
(`FUSE_MISMATCH=0` on native and c; `ai/tests/noema_v3_01_finite_diff` and
`ai/tests/noema_v3_04_ek_hnb_causality` pass on native, vm and c), so the fused
path is what shipped - but anyone porting the perf story to the C backend
should know the kernel-level gain does not carry over.

End to end, over 12 paired rounds of the training CLI timed with its own
`q6_compute_cost_ms` counter: median 5455.5 -> 5052.5 ms, `0.926x`. Individual
6-round batches measured `0.927` and `0.963`, so quote the combined figure and
treat anything under ~4% here as noise.
