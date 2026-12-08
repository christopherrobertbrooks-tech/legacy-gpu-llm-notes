# Strata update 2026-12-08 — Volta sm_70 speed + V100 fixes on main

New main HEAD: `3f72fa282604d2405e00a73c928c5076bc0c0df0` (Dec 8, 0.2.29 stamp; 400 commits since `209be8e6`).
Previous HEAD (rollback point for this round): `209be8e612f987e3f1ccb76f74e2dd16368106eb` (Dec 6 note's target — its sm_70 items are still untested; fold them into this round's test).
Current deployed on gateway: v0.1.41 (`fb58e0d`) — ROLLBACK TARGET if the test is worse. Do NOT change llama-swap's live config for the test. V100 is busy serving Gemma for Sprocket — test only in a window Chris offers.

## Meaningful commits (all new since Dec 6; the Dec 6 sm_70 items are NOT repeated here)

Volta / sm_70 speed — the headline:
- `5c92a5cb7a45` — opt(volta): Smem70 K/V union for 2 blocks/SM on fp16 and k8v4 (-41% prompt attn) (#8411). Direct V100 prefill win, claimed -41% prompt attention.
- `da8274aefab6` — Volta (sm_70): enable STRATA_PF_WMMA for Q4_K, Q5_K, Q6_K, IQ3_S and IQ4_XS down projections (#8419). WMMA prefill on sm_70.
- `0b5ecf0db4fd` — fix sm_70 build: incomplete type in native_gu_fused_kernel fallback (#6725). Needed to build the sm_70 engine at all.
- `6e5c7019b26c` — fix(cuda): harden Pascal/Volta (sm_60/61/70) CUDA 12.x & volta-forever guards and spills. CUDA 12 hardening for the V100.
- `3b18f57732d1` — fix(q4lite): unify win_tc_min_n=4 and gate V100 cublasLt / <14GiB gdn_bf16 for 100% 4/4 Golden. V100 correctness fix.
- `e53375dc2b01` — q4lite: fix Compact EXACT/MTP-N3, 16GB DFlash2/partial-VRAM MoE, and V100 KL. V100 fix.
- `9a6747c01011` — nv8211: Volta and Turing keep the released behaviour unless asked. Guard, no gain — just confirm no regression.

100%-resident / expert cache (his Coder IQ1_M is fully VRAM-resident):
- `202b7c6f25bf` — Auto-enable per-layer sized ExpertCache and allow --serve without --expert-profile when 100% resident.
- `3d28807ad37a` — prefill: zero-borrow owned chunk fast path when 100% experts resident. Prefill speed for his exact config.
- `a0d31c385819` — perf(cuda): opt-in expert-indexed resident_plan kernel (STRATA_RESIDENT_PLAN_FAST=1|2). Try =1 and =2.
- `ae7341b2e56e` — generate: expert-cache auto sizing prices the mean blob only where the cache opens at that size.

Quant / other:
- `e9ac43b331a3` — Add CUDA IQ1_S (19) and enable IQ1_S/IQ1_M in STRATA_D_FMTS. New quant at/below IQ1_M in the CUDA engine — check whether IQ1_S Coder becomes an option.
- `aa611eaf7274` — Revert #7919 for 0.1.76: root-checkpoint split costs 16-38% of 4K prompt speed on cards where the model spills. His Coder fits VRAM so likely no effect — verify no spill at his context sizes, then ignore.
- Qwen4 DFlash2 on CUDA (`61c21fece271`, `a2234385e948`, `4eb20011c324`) — only relevant to the queued Qwen4 A/B from the Dec 5 note, not to Coder.

## Task for Claude Code

1. Check whether these fixes exist in / apply to the deployed v0.1.41 line, or whether testing means moving to the newer engine line (0.1.75.x/0.1.77 / main `3f72fa28`). Separate checkout/binary; live Strata untouched until a decision.
2. Build the candidate. If the sm_70 build fix (`0b5ecf0d`) is what unblocks the build, say so.
3. A/B before/after on the V100, Coder IQ1_M baseline: decode tok/s + prefill tok/s (esp. prompt attention — `5c92a5cb` claims -41%), plus a HumanEval spot-check (greedy, thinking off). Include the still-open Dec 6 items in the same run: prompt lengths of 8+ tokens, and `STRATA_Q4_D_HC` unset vs `=1`.
4. Also test: `STRATA_RESIDENT_PLAN_FAST=1` vs `=2` vs unset; and whether the auto ExpertCache / zero-borrow path changes anything at 100% resident.
5. Adopt only if better. ROLL BACK to `fb58e0d` (v0.1.41) if slower or worse, and report the numbers either way.
