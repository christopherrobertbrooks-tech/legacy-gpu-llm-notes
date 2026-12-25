# Strata update 2026-12-25 — A/B test, roll back if worse

For Claude Code on ember-gateway. Queued only: run when Chris offers a V100 window (card serves Sprocket). This stacks on the Dec 21-24 queue — test current HEAD once, do not re-test each intermediate commit.

- Upstream: Niko1221/Strata HEAD 64056e7d70b1a39ab2a69bb5bb33896e881a7bfd (release 0.2.42 / engine 0.1.94, commit 20026432573c5bef61c1a5fcfaca02d79dc98886)
- Rollback / prior HEAD: b931c30634583e5db46bb8ef95433b13d588c249
- Chris's setup: Coder IQ1_M, Tesla V100 32GB (sm_70, CUDA 12 engine), 16GB system RAM, low-RAM mode. Deployed gateway engine is v0.1.41 — re-check findings against it.

## Meaningful commits (90 new since b931c306)
- b07594a07b98b5f412d835f3cd28f9aa7adb2b0b — NemoChonk cleanroom IQ1_S (type 19) across all 4 backends.
- 6146f786b9361d32218841cdc66bb2e52d1fb7ca — all 5 official ISTA-DASLab GSQ-RCO GGUFs shipped as recommended in App/TUI.
- 64056e7d70b1a39ab2a69bb5bb33896e881a7bfd — NemoChonk Vision defaults to CPU on <=32 GB discrete cards for GSQ-RCO builds (V100 32GB class; frees VRAM).
- 1e438407320b78a1bfb7e04b3e023382ba4637da — GGUF expert-pool seeding with routing prior, speculative decoding gated on expected hit mass, DMTP-5 drafter load failures non-fatal (clean fallback to plain decode).
- c7d194d2f53c28df6fb90709972b41473ed4875e — honor clamped Tmax on cold prefill/serve paths on tight-VRAM GPUs.
- 9b11e4ba0c6bbeeb3d6cdd574f0d1ade9e077864 / d79700b21904bab448bc63ee4a0858821b7f1f47 — expert-pool promotion sync; restore every lent expert slot after a prompt in partial layout.
- 09208c98474b4ce87391995c24283604a7a0d580 / 26b2d9dbe1604871dc3db228e8bbee8066584a5b — opt-in Q2_K / Q3_K prompt experts in native_expert_i8 (possible prefill gain).

Rest was SYCL/HIP/Metal/Windows/Glimmer/dsv41-specific (incl. dsv41-only --decode-graphs and --gpu-mode peer) — ignore for the V100 coder stack.

## Test plan
1. Pull HEAD 64056e7 in a testable way; keep b931c306 (and the deployed v0.1.41 engine) intact for exact rollback.
2. No new model/quant download (IQ1_S, GSQ-RCO GGUFs) without Chris's explicit say-so — flag sizes/quality tradeoff to him first.
3. A/B before/after on the V100: decode + prefill tok/s on the usual Coder IQ1_M benchmark, expert-cache hit behavior, and a HumanEval spot-check. Also verify tight-VRAM Tmax clamp behavior at long context and that a missing/broken drafter now falls back instead of failing load.
4. Adopt only if better (speed first, no quality regression). ROLL BACK to b931c306 if slower or broken, and report numbers either way.
