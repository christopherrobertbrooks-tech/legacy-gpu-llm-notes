# Strata v0.2.49 — A/B test queued (2027-01-02)

For Claude Code on ember-gateway. Do NOT run this while the V100 is serving Sprocket — wait for a window Chris offers. This stacks on the Dec 21-31 A/B queue; test the new HEAD once rather than each release separately.

- Repo: Niko1221/Strata
- Previous watched HEAD (rollback target): 0ad1f3d24c201765f14a0946cff9b4547b2c0daf
- New HEAD to test: 3a78c82f1db91b6caccec3d5a8b0a4a284372aa0 (v0.2.49 wave, 251 commits)
- Note: Chris's deployed gateway engine is v0.1.41, not the public 0.2.x line — verify what is actually running before/after, and do not disturb the serving setup without Chris's go-ahead.

## Why this one matters (V100 32GB sm_70, CUDA 12, 16GB RAM, low-RAM)
- 471bc7623cab — glimmer: Pascal sm_61 / Volta sm_70 / Turing sm_75 kernels; Volta exact int8->FP16 mma.sync m8n8k4 verify, fused tiles70 QKVG & FFN, Tree-16 mask in split attention.
- 152fb9b8532d — inkling2/cuda: all-arch fast paths incl. Volta sm_70 exact m8n8k4 INT8->FP16 Tensor Core kernel for GGUF formats, Q8 row-GEMV + FP16 router cache on sm_70.
- 259000d9e373 — q4_lite: keep pinned host expert arena when prefill borrows cache slots (low-RAM relevant).
- 8bdf26f577cd — dequant_bf16: Q8_0->FP16 pair dequant kernel on sm_70+ under STRATA_DQ_FAST.
- 7affa133d062 — cuda: fix write_bf16 on CUDA 12.0/12.1 for < sm_80.
- 654d66375476 — ncx: stop MADV_HUGEPAGE on conversation parking (avoids up to 83s compaction stalls under page-cache pressure), add --conversation-cache-reserve.
- Secondary: e673e1acf70c (q4_lite native_dense Q5_K/Q6_K split tensors, HC residency before expert cache), fc12cc59552f / 8f1a95e15f44 (ncx speculative verify speed).

## Test protocol
1. Record current working commit/version exactly before touching anything.
2. Pull/build the new HEAD in a testable, reversible way (separate checkout/build dir; do not overwrite the working install).
3. A/B before/after on the V100, same model/quant/prompts: decode tok/s, prefill tok/s, host RAM peak in low-RAM mode, and a HumanEval spot-check (or the usual correctness spot-check) for output sanity. If Glimmer/Inkling2 models are available locally, also smoke-test one on sm_70; do not download large models without Chris's OK.
4. Adopt only if speed and correctness are at least as good, with no host-RAM regression. ROLL BACK to 0ad1f3d24c201765f14a0946cff9b4547b2c0daf (or the recorded working commit, if different) if slower, OOMs, or outputs degrade.
5. Report numbers back in the notes repo / to Chris: before vs after tok/s, RAM, correctness, and the adopt/rollback decision.
