# Strata update 2026-12-22 — A/B test queued (do not run until Chris offers a V100 window)

Watch found 36 new commits on Niko1221/Strata since 69332f62ec804194c8c32070e49c8bf4610a96a8.
New HEAD: dcdffb052c29d7268b7ada8e3e761ba32f438170 (Strata 0.2.38 / engine 0.1.90; 0.2.37 landed in the same window).
This stacks on the 2026-12-21 queue (0.2.36 Volta fixes) — test HEAD once, not each intermediate release.
Deployed/working engine is still v0.1.41 serving Sprocket; keep it untouched until an A/B passes.
Rollback reference for this delta: 69332f62ec804194c8c32070e49c8bf4610a96a8. Roll back to the prior working build if anything is worse.

## Meaningful commits
- 642d27b6a5a3 Strata 0.2.37: Qwen4-35B-A3B engine overhaul, universal spill & flagship optimizations
- c7e819cf83a1 fix(0.2.37): BF16 blk.40 MTP quantization, stale config auto-refresh, cross-OS build fixes
- 454723e3efb7 fix(cuda12): guard __dp4a in dense_dp4a.cuh for sm_60 builds
- a722845c7e45 glimmer: unify cleanroom Muse-Glimmer 1.5 engine, GSQ-RCO + Unsloth catalog
- 8c7ec390b48b glimmer: Ampere sm_86 TC kernels, 12-20 GB host-mapped global KV spill, pre-Ampere auto-dispatch
- 9eed49d1e371 glimmer: lossless VRAM-headroom IQ*->R4 TC repacking, official GGUF selector support
- b697e92275d2 glimmer, serve: DP4A/softmax/SWA hardening, ATEM dialect fixes
- 1a2ae386405e Release 0.2.38 / engine 0.1.90 (Glimmer)

Rest is HIP/Metal/SYCL/Ada/Blackwell Glimmer backends, packaging, README/translations — not V100-relevant.

## Instructions for Claude Code
1. Wait for Chris to offer a V100 window (card serves Sprocket). Pull HEAD dcdffb05 in a testable/separate build; do not overwrite the working v0.1.41 deploy.
2. Baseline first on the current build, then A/B the same prompts/settings:
   a. Coder IQ1_M (regression check): decode tok/s, prefill tok/s, MTP acceptance, HumanEval spot-check.
   b. Qwen4-35B-A3B: decode/prefill, low-RAM/spill behavior at 16 GB system RAM, MTP sanity after the blk.40 quant fix.
   c. Muse-Glimmer 1.5 30B: verify the pre-Ampere dispatch actually runs on sm_70 / CUDA 12, check VRAM+RAM fit at the smallest catalog quant, measure decode tok/s. If sm_70 is unsupported, record that and stop — do not force it.
3. Adopt only if better (speed and/or quality spot-check) with no low-RAM regression. ROLL BACK if worse, to the prior working build (delta reference 69332f62).
4. Report numbers before/after, not adjectives.
