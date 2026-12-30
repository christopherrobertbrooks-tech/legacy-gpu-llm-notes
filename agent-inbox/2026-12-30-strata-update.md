# Strata update 2026-12-30 — A/B queued, do not run until Chris offers a V100 window

Repo: Niko1221/Strata
Previous watch HEAD: 233fe3b3d56092434d36943ce7128b102cda3534
New HEAD: 03bfd7fa6b43cb5cde8f060b01ffb526eda0d7b3
195 new commits; releases v0.2.46 (engine/control 0.1.98, d339af10) and v0.2.47 (0.1.99, 03bfd7fa).

This stacks on the Dec 21-29 queued A/Bs. Test HEAD once when Chris offers a window (V100 serves Sprocket — his call), not each daily increment separately. No new model download without his say-so.

## Meaningful for Chris (V100 32GB sm_70, CUDA 12, 16GB RAM, low-RAM Coder IQ1_M)

- `3fffedab` — ncx: sm_70 FP16 WMMA grouped expert kernels for NemoChonk packs, bit-identical. Direct Volta speed candidate.
- `16c82703` — qwen4-control: 16 GB Linux OOM fix (plus P0 crash fallback, 16 GB Mac default). Exactly his RAM size.
- `7167588a` — fix v0.2.45 ncx regression that could garble CUDA GGUF IQ output with `--tmax < 128`. IQ-path correctness.
- `c2dd6efd` + `4eb9306a` — q4_lite elastic ExpertCache: non-VMM BankedSlabs path, plus `STRATA_EXPERT_CACHE_BANKED=1` diagnostic to verify it.
- `965ae966` + `177e1136` + `3c6f0283` — q4_lite core: E9 wide suffix-copy verify, E7 prefill yield/batch planner, E12 cold-KV SSD spill, tight-VRAM restore guard, MTP OOM fallback, elastic KV spill, OOM backoff.
- `e3f9a195` — count expert arena in `--batch` RAM check when RAM is tight.
- `b7e22e6d` — hy4flash CUDA 12.8 build fixes. Build-path only; verify the CUDA 12 build still compiles for sm_70.
- `04a7b45f` — v0.2.47 RC polish: launch-plan speedup, all-GPU elastic vision, kv-resident auto-engage changes. Watch that defaults did not shift under the Coder IQ1_M low-RAM launch.
- Secondary/speculative: `fec7f23e` batched GDN state commit in decode; `b2f155e9` DFlash2 calibrated Tree-16 selector. Test separately from defaults.
- Quant pins only, no download: `d78904b1` Qwen4 Unsloth Dynamic v3.5 pins; `2a06cbca` BF16 output.weight served as Q8_0.

Rest: SYCL/HIP/Metal/sm_120/Windows/UI/docs/packaging — skipped.

## Test plan

1. Before pulling anything, record the exact currently-working commit SHA/version on ember-gateway (deployed engine was v0.1.41 per Chris's notes — verify on the box, do not assume). That recorded SHA is the rollback target. For this increment alone, rollback is 233fe3b3d56092434d36943ce7128b102cda3534.
2. Baseline first on the current build: Coder IQ1_M low-RAM decode/prefill tok/s, MTP acceptance, peak system RAM, startup/load time, HumanEval spot-check.
3. Pull 03bfd7fa in a testable way (separate checkout/build, do not overwrite the working build), re-run the same measurements with identical flags/prompts.
4. Specifically check: sm_70 build under CUDA 12 (b7e22e6d), no IQ-output garbling at small --tmax (7167588a), peak RAM / OOM behavior at 16GB (16c82703, e3f9a195), expert-cache behavior (c2dd6efd, verify with STRATA_EXPERT_CACHE_BANKED=1 if needed), and that launch defaults / MTP acceptance did not regress (04a7b45f, 177e1136).
5. NemoChonk sm_70 WMMA (3fffedab) only if Chris approves that test in the window; compare decode tok/s bit-identical output vs before.
6. Adopt only if equal or better on speed, RAM, and spot-check quality. ROLL BACK to the recorded working SHA if worse on any of them, and report numbers either way.
