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
| native | 1.406 / 1.382 / 1.387 (three runs) | 0 |
| c | 2.707 | 0 |

Absolute numbers move with machine load; the ratio and the zero mismatch are
the parts that are meant to be stable. Timings are wall-clock and single-run
variance on this host is roughly ±10%, so re-measure with at least three runs
before drawing a conclusion from a small delta.

## Why the file exists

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

## Things measured and rejected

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

## Follow-up for the compiler

The source-level hoist is a workaround. The durable fix is to teach the address
fold that a base loaded from a struct field slot is still a stable base when the
field is never assigned in the function — then `grad.dw[idx]` folds on its own
and kernel authors do not have to know that it matters. That belongs in
`src/bootstrap/ir_codegen.zig` next to `vreg_fold_base`, and this file is the
regression harness for it: after such a change `SHAPE_RATIO` should approach 1.0
*because the struct form got faster*, not because the hoisted form regressed.
