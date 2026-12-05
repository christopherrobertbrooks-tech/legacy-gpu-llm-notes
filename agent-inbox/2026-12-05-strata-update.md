# Strata update 2026-12-05 — 0.2.28: Qwen4-35B-A3B released, Volta sm_70 kernels land

Upstream HEAD: `f60fcb314f0e6e58f0609fbcd1b1e83eb263e800` ("Merge v0.2.28 (e654c31512) into main").
Previous HEAD (rollback point): `781d7d55abe30e99eb9394a8601f68536cf99f6c`.
Deployed engine stays v0.1.41 (`fb58e0d`) — do NOT touch the live config. Test in a separate checkout.

## What changed (670 commits, mostly the 0.2.26/0.2.27/0.2.28 integration lanes landing on main)

- **Qwen4-35B-A3B released in 0.2.26** (`fe4fec3ac408`) — new model family, successor to Qwen3.8-Flash-Next. UD quants pickable incl. UD-IQ3_XXS / UD-IQ4_XS (`81922cfe4bdc`).
- **Volta sm_70 kernels and defaults merged** (`8d3f6e511ccc`, PR #7765) — Qwen4 engine now has V100 kernels by default.
- **Tensor-core prefill on by default for CUDA sm_70+** (`8981f2dc2a48`) — direct V100 speed item.
- **q4lite decode opts on by default** (`58763cd3c756`: argmax, fused hc read, merge+inject, PLE overlap, router MLP).
- **MTP SpecDecoder ready for Qwen4 .strata builds on CUDA** (`507f1b34b267`, `e3fedae5c9fe` — `--mtp <MTP.strata> --spec 2`).
- **V100 evidence exists**: Qwen4-35B-A3B Q8 bench on 3x V100 (`d75f66821362`, PR #7774); docs on 3x V100 (`48c510c3b49a`, `fd8d1a2d6c66`).

## Caveats (do not over-claim)

- int8 prefill default is sm_80+ only (`9eb101b63020`) — V100 excluded.
- Fused-KQD prefill default only CC 12.0/8.9/8.6 (`0f533457676c`) — V100 excluded.
- All Qwen4 V100 numbers so far are 3x V100. Single-card 32GB fit and speed unmeasured.
- 0.2.x (strata-q4-lite) is a separate engine line from deployed v0.1.41.

## Test (A/B, adopt only if better, ROLL BACK if worse)

1. Separate checkout at `f60fcb31`. Build the CUDA 12 engine.
2. Qwen4-35B-A3B UD-IQ3_XXS (IQ4_XS if it fits 32GB) vs his Qwen Coder IQ1_M baseline: decode tok/s, prefill tok/s, HumanEval spot-check.
3. MTP on vs off on the same Qwen4 quant.
4. Adopt only if faster at equal quality. If slower or broken: roll back — repo to `781d7d55`, engine stays v0.1.41 `fb58e0d`, report the numbers.
