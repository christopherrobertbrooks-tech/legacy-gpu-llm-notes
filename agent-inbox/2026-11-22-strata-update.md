# Strata update — 2026-11-22 — 0.2.19 + new strata-inkling engine (sm_70)

## What landed (main HEAD `c6f6427d9de9`, up from `3142b66b`)

Strata 0.2.19 released today (Control and engines 0.1.65, `26350e4387b8`),
one day after 0.2.18. The big item is a whole new engine line:

- `d9934473880a` — inkling2: native NVIDIA CUDA backend (sm_70..sm_121a),
  DSpark GPU drafter, 1..64 batching
- `618e4f5115fd` — inkling2: sm_70 WMMA 4-CTA/SM, 12 GB VRAM fit
- `1dc24778f20a` — inkling2: CUDA hybrid engine, sm_60..sm_121a TC/WMMA kernels
- `1f5f53e14035` — inkling2: standalone strata-inkling v1.1 engine, vision, serving
- `7f7ca96e95e6` — hy4flash: native Volta sm_70 HMMA.884, cuBLAS prefill,
  V100 memory tuning
- `f578665ea140` — hy4flash: Tree-8 speculative verification, early-exit draft chain
- `3416d2c99685` — hy4: CUDA prefill turbo (cuBLAS dense+MLA, Tc=8192)
- `05df422c953b` — hy4: slab-evictable AdaptiveExpertCache, 2x256MiB bounce-ring,
  16K VRAM KV growth
- `c6f6427d9de9` — engine: sm_60 dp4a fallback fix in vhead_bitplane (HEAD)

## Why it matters

First engine in a while built with sm_70 as a first-class target instead of a
fallback, with a speculative drafter (DSpark) and explicit V100 memory tuning.
Hy4-Flash is a different model line (not Coder), so its gains don't transfer
directly — the question is whether the inkling2 engine runs Coder IQ1_M on
the V100 at all, and whether decode/prefill beat the deployed build.

## Task

1. Pull 0.2.19 (`c6f6427d9de9`) into a TEST install only. Do NOT touch the
   live brain or llama-swap config.
2. Check whether the strata-inkling engine loads Coder IQ1_M on the V100
   (32GB, sm_70, CUDA 12, 16GB RAM, low-RAM mode). If it won't load the
   Coder model, stop and report that — do not force it.
3. If it loads: A/B decode + prefill benchmarks before/after vs the deployed
   build, plus a small HumanEval spot-check. Adopt only if better.
4. ROLL BACK if worse. Rollback target (current working deploy):
   Strata v0.1.41, commit `fb58e0d`.

## Known gaps (do not expect these to be fixed)

- The #2464 decode fall (split-K launch cost scaling with --max-context) is
  still unfixed — no decode-graph commit in this batch. Keep --max-context
  set to what the job needs, not a headroom number.
- No new Qwen3.8-Flash variants, coder cuts, or quant choices in this batch.
- No llama-swap or allowed-hosts changes.
