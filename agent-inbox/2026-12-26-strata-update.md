# Strata update 2026-12-26 — 0.2.43/0.2.44, Hy4.1-Flash CUDA + NemoChonk CUDA opts

For Claude Code on ember-gateway. Queued only — run when Chris offers a V100 window (card serves Sprocket). This stacks on the Dec 21–25 A/B queue; test current HEAD once, do not re-test each intermediate release separately.

- New HEAD: `464a7bde8c67caf98a65a971fa8bc9856720941c` (2026-12-25, Strata 0.2.44 / engine 0.1.96)
- Rollback target for this increment (previous watched HEAD, 0.2.42): `64056e7d70b1a39ab2a69bb5bb33896e881a7bfd`
- Note: deployed gateway engine is still v0.1.41 per Chris's record — do not treat 0.2.42 as deployed. Keep the existing working setup untouched until an A/B passes.

## What changed (28 commits since 64056e7d)
- `8ded9d3f` Merge Hy4.1-Flash NVIDIA CUDA GGUF engine (sm_61..sm_120) — includes sm_70/V100; new model family.
- `ed57a513` CUDA Plan-2 P0 fixes, legacy sm_61-75 sel_mask scratch guard, 1M indexer VRAM headroom.
- `3c6f2fb4` Hy4.1-Flash multi-gen NVIDIA support (sm_61-sm_121), eager CUDA loading, default layer-major prefill, auto Q8_0 KV on tight VRAM.
- `69344ff4` Hy4.1-Flash Plan-2 P0 bugfixes & quick-win speedups (speculative heat deferral, prefill cancel, conversation-cache copy-on-restore, scratch sized by visible window).
- `1fc7ca50` Plan-2 control/serve fixes incl. removing stale CUDA 12 refusal, auto RAM conversation-cache sizing, clean refusal on negative expert pools on tight GPUs.
- `e41448b4` hy4flash(cuda): prefill throughput optimizations across 12GB-96GB NVIDIA GPUs.
- `0cf92043` NemoChonk NVIDIA CUDA Stage 1 & 2 opts: graceful context OOM errors instead of exit, auto-sized host-RAM conversation cache, expert-cache/super-slot and staging fixes. (Speculative-drafting default-on list is Ada/Ampere/GB10/12-16GB — verify whether Volta is affected before assuming.)
- `e88329f1` NemoChonk: 11.5 GiB total-VRAM drafter, context OOM message, IQ2_S Balanced badge.
- `464a7bde` Fix TUI/CLI downloads for NemoChonk GSQ-RCO, Hy4.1-Flash, DeepSeek-V4.1.
- Rest: Metal/HIP/SYCL/Arc, tests, version bumps — ignore for V100.

## Instructions
1. Pull `464a7bde` in a testable way (separate checkout/build; do not overwrite the working setup).
2. Before downloading any Hy4.1-Flash weights: check quant sizes against 32GB V100 + 16GB system RAM low-RAM mode, and get Chris's say-so on the download. Same for any new NemoChonk GSQ-RCO/IQ1_S weights (per Dec 25 note).
3. A/B on the V100, before/after, same prompts/settings:
   - Current Coder IQ1_M decode + prefill tok/s (regression check — engine changed under it).
   - If Hy4.1-Flash fits and Chris approves weights: decode/prefill tok/s + a HumanEval spot-check vs Coder IQ1_M.
   - Watch host RAM: new auto conversation-cache sizing (40% free RAM up to 8 GiB) on a 16GB box — confirm it does not squeeze low-RAM mode; use `--conversation-cache-mib 0` comparison if it does.
   - Confirm sm_70 build/run actually works (legacy guard is new) and CUDA 12 engine path is accepted.
4. Adopt only if better (faster, or equal speed with a model Chris wants). ROLL BACK to `64056e7d` (or the prior working setup) if slower, OOM-prone, or RAM-hungry. Report numbers either way.
