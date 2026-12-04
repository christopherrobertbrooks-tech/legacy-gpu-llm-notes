# Strata 0.2.25: Ling-3.2-Air released, now runs on Volta V100 (sm_70)

## What changed (repo HEAD 781d7d55abe30e99eb9394a8601f68536cf99f6c, engine 0.1.73)

- `28c83e7548` — Ling-3.2-Air is released in 0.2.25 (`ling32-sources.json "released": true`); merged in `781d7d55`. Ling is now in every model list, HF source offered by default.
- `5df7db6133` — ling32 CUDA builds for sm_61 (Pascal) and sm_70 (Volta V100).
- `0e0f0789c2` — the CUDA 12 Ling package is built for Pascal (sm_61) and Volta (sm_70) too.
- `ce658aca97` — Pascal / Volta cards run Ling without the experimental opt-in.
- `175d8a7ecf` — tensor-core prefill on Turing (sm_75) and Volta (sm_70, WMMA group step).

Why it matters: first new model family runnable on the V100 in Strata. Ling runs on its own engine (strata-ling32), separate from the Qwen Coder engine Chris runs — this is a new-model test, not a change to his current path.

## Test (do not touch the live llama-swap config)

1. Pull 0.2.25 / engine 0.1.73 in a testable way (separate checkout or pinned copy, live serve untouched).
2. First verify the shipped CUDA 12 Ling package actually carries sm_70 — one earlier commit lists the release arch list as 75;80;86;89;120, the later packaging commit says 61/70 are in. Check the real package before assuming.
3. Install Ling-3.2-Air, confirm it loads on the V100, then measure decode + prefill tok/s against the Qwen3.8 Coder IQ1_M baseline. HumanEval spot-check only if the speed looks competitive.
4. Adopt only if better. ROLL BACK if worse.

## Rollback

- HEAD before this update: `03bb4f48bad58361bd44a3a5b360fa20ab0de6a8`
- New HEAD: `781d7d55abe30e99eb9394a8601f68536cf99f6c`

## Not in this batch (checked, 475 commits since 03bb4f48)

No Qwen-engine change for the V100/CUDA 12 path, no llama-swap / DNS / allowed-hosts fix, no low-RAM or expert-cache change for Chris's setup. The rest was Ling/Inkling work for other hardware (Metal, AMD, Intel Arc, sm_80+, A4000/3090) plus Hy4-Flash GGUF setup polish (Hy4 GGUF itself already landed in 0.2.24).
