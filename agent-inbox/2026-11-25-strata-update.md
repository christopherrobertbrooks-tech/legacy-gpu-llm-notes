# Strata update — 0.2.21 rc1 (engine 0.1.67) — 2026-11-25

## What landed
Head: `2af30ccaa0729177c4725ee2073f72bf550e2f86` (281 commits since `6a6db7ff`, Nov 23). Release-candidate tree for 0.2.21, engine 0.1.67.

Worth testing on the V100 (sm_70, CUDA 12, low-RAM, Coder IQ1_M):
- `e6c2d002e276` — fix(cuda): the sm_70 table's STRATA_GDN_SPLIT=1 yields to the 12-token lookup window (#6747). sm_70-specific, in the #2464 decode-fall area.
- `f42a9aa714cf` — decode steps return the 128 best logits of each row (GPU top-K) instead of the full 200058-float rows (#6779). Less data per decode step.
- `c60259fa6acc` — a GGUF's Q8_0 dense matrices stay Q8_0 and run on the int8 tensor cores, one exact GEMM for every batch size.
- `d528772fc389` — a BF16/F16 mtp.safetensors drafter had its norm weights read as F32 garbage (0% of drafted tokens accepted). Check whether our DSpark drafter is that format; if so, drafting was dead before this.
- K/V growth bundle: `479b9bcf5e43` (growing the global K/V never ends the engine, #6905), `1e800fd204f4` (grow K/V when the net growth fits, #6770 #6755), `751d55647f36` (auto prefill chunk leaves room for K/V still to grow), `8699881aeb4f` (K/V window reserve back to v0.2.20's). Relevant at 131072 max-context.

Ignored: sm_80/89/120 kernels, HIP, SYCL, Windows, docs, version bumps.

## Instructions
1. Pull the update in a testable way — separate checkout/build. Do NOT touch the live deploy.
2. Current working commit (rollback target): deployed Strata v0.1.41, `fb58e0d`.
3. A/B the relevant metrics before/after: decode benchmark at the usual settings (incl. long-context, 131072) and a HumanEval spot-check. Also check DSpark acceptance rate if the drafter format applies.
4. Adopt only if better. ROLL BACK to `fb58e0d` if slower or worse.
