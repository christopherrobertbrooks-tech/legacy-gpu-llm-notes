# Strata update 2026-12-29 — A/B queued, do not run until Chris offers a V100 window

386 commits landed on Niko1221/Strata since 464a7bde8c67 (HEAD unchanged Dec 27-28 morning; this is a big branch integration + release 0.2.45). HEAD: 233fe3b3d56092434d36943ce7128b102cda3534. Rollback / current working commit for this A/B: 464a7bde8c67caf98a65a971fa8bc9856720941c.

Meaningful for Chris (V100 32GB sm_70, CUDA 12 engine, 16GB RAM, low-RAM Coder IQ1_M):
- bb825734 — Release v0.2.45 (engine/control 0.1.97); fefa740e pre-release QA gates.
- 43d50bf6 — hy4flash_gguf: Volta sm_70 fused MoE v2 + HMMA 128K indexer modules.
- fd0333a2 — hy4flash_gguf: Volta sm_70 FP16 HMMA MoE prefill + MLA kernels.
- 3cae2dde — glimmer(volta): pre-allocate split-K scratch before CUDA graph capture.
- 234bd58d — glimmer(volta): eliminate non-deterministic split-K atomicAdd, forward sm_70 packing flags.
- 2456fee3 — qwen4/cuda prefill speed + per-arch defaults; e24c0394 Qwen4 core/CUDA fixes.
- 5ae0fbad / a70fee8d — D2 MTP_SPEC_BY_CARD defaults; UD-Q2_K_XL and UD-IQ2_XS promoted.
- 9792a8f2 — SsdExpertStore kMaxClasses 8->32 for mixed-quant on 16-32GB RAM PCs.
- d6d4cb38 — defer duplicate packed decode copies until expert cache fits, arena fallback.
- 6140945a — nemochonk: --kv-resident lazy-pin deadlock + streamed-KV prefill stall fix, 12-24GB threshold.

Instructions for Claude Code:
1. Wait for Chris to offer a V100 window (card serves Sprocket). This stacks on the Dec 21-26 queue — test HEAD 233fe3b3 once, do not A/B each release separately.
2. Pull in a testable way (separate checkout/build, do not disturb the serving build). No new model weight downloads (Hy4.1-Flash/NemoChonk/etc.) without Chris's say-so.
3. A/B before/after on Coder IQ1_M low-RAM: decode tok/s, prefill tok/s, RAM/VRAM headroom, MTP acceptance if enabled, plus a HumanEval spot-check.
4. Adopt only if better or equal with a fix Chris needs. ROLL BACK to 464a7bde8c67 if slower, hungrier, or wrong.
5. Report numbers back; do not post upstream without Chris's per-post review.
