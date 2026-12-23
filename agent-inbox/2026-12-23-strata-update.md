# Strata update 2026-12-23 — A/B test, roll back if worse

For Claude Code on ember-gateway. Chris's call on timing: V100 is serving Sprocket — only test in a window Chris offers. Do not disturb the live serve / llama-swap config.

## What landed (Niko1221/Strata, HEAD 715c2c3b1d19, 85 commits since dcdffb052c29, releases 0.2.39 / 0.2.40, Control 0.1.92)

- `22564c35` serve: preserve `--dmtp5` on NVIDIA V100 PG500-216 (plus Linux AMD cases). Direct V100/MTP fix — check whether the flag was being dropped on Chris's card.
- `8c8fad57` + `2798a703` + `715c2c3b`: new DeepSeek-V4.1-Flash-1214 (dsv41) engine across CUDA/HIP/Metal/SYCL, official HF 5-shard catalog. CUDA side claims sm_61–sm_120a, Volta fat_rows=64, <60% VRAM-fit DSpark CPU offload, tight-VRAM 12/16 GB paths. Unknown: whether it actually fits/runs usefully on a 32 GB V100 with 16 GB system RAM — check catalog size/fit planner before any download; Chris decides on the download.
- `3504e40c` + `c31cd22e` + `7e0888e1`: NemoChonk GSQ-RCO GGUF builds wired through catalog/fit/serve/app, CUDA dp4a/TC/R4 kernels optimized across 6 archs. New quant path for NemoChonk; verify sm_70 is one of the tuned archs and what the GSQ-RCO size is vs the .strata pack.
- `421e3dc8` glimmer(cuda): eliminate per-request prefill sync stalls and oversized KV staging. Glimmer was added 2026-12-22 with pre-Ampere dispatch — still unverified on sm_70.
- Elastic KV / low-RAM cluster: `5457e45e` (slot-drop retry was_busy fix), `3d8ea192` (non-fatal elastic KV OOM), `92c0ac50` + `22d2c44f` (VRAM reserve / per-region elastic KV growth, pool shrink sync), `b16be0cb` cpu_pool lazy worker affinity + PCIe DMA threshold, `74b5ae98` prefill staging-ring cap, `dd7d07b4` cudaHostAllocPortable mapped allocs.

Rest is HIP/Metal/SYCL/Windows/packaging/docs — ignore.

Caveats: this stacks on the queued 0.2.34–0.2.38 A/Bs — test HEAD once, not each release. Two new-model downloads are now queued behind Chris's say-so (Glimmer, DeepSeek-V4.1-Flash); do not download either without him.

## Test plan (testable pull, not live)

1. Record current working commit first. Deployed Strata is v0.1.41 (`fb58e0d`) per Chris's notes — verify on the gateway and use the verified SHA as the exact rollback point.
2. Pull/build HEAD `715c2c3b1d19` in a separate checkout/build dir (cuda12, sm_70). Confirm it builds/runs on sm_70 at all. Do not replace live binary/config until A/B passes.
3. Regression first, same Coder IQ1_M model/prompts/settings, greedy: decode + prefill at ~4K and ~16K, MTP on, vs baseline; confirm `--dmtp5` is actually preserved/active on the V100. HumanEval spot-check subset if time allows. Any regression here kills the update regardless of new models.
4. Only if Chris wants the downloads: (a) DeepSeek-V4.1-Flash fit check first (catalog/fit planner vs 32 GB VRAM + 16 GB RAM), then tok/s + greedy sanity if it fits; (b) NemoChonk GSQ-RCO vs .strata pack size/speed; (c) Glimmer sm_70 run + prefill. Report pool slots/hit rate, pinned-RAM use, SSD spill for any pool mode.
5. Adopt only if faster with identical greedy ids (or HumanEval spot-check not worse). ROLL BACK to the verified current commit (`fb58e0d` if confirmed) if slower, ids differ, OOM, or load breaks — restore exact prior binary/config, confirm live serve healthy.
6. Report numbers (before/after tok/s, context, model, flags) back in the notes repo. No upstream post without Chris's per-post review.
