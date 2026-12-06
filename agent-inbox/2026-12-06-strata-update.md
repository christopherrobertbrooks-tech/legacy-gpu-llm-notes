# Strata update 2026-12-06 — V100 / sm_70 fixes on main

New main HEAD: `209be8e612f987e3f1ccb76f74e2dd16368106eb` (Dec 5, 42 commits since `f60fcb31`).
Current deployed on gateway: v0.1.41 (`fb58e0d`) — ROLLBACK TARGET if the test is worse.

## Meaningful commits (all Dec 5)

- `07e17e759123` — q4lite on sm_70: prompt attention uses the Volta kernels; a V100 can read prompts of 8 tokens and more.
- `ce3a957d8cc7` — q4lite decode: the one-kernel hyper-connection read is off below sm_75 (`STRATA_Q4_D_HC=1` forces it).
- `8f63c205a93a` — settings register: `STRATA_Q4_D_HC` default is off below sm_75 (V100-FIX 8a78909881).
- `162e5e90c846` — qsa_prompt_attn: the sm_70 kernel body is compiled only into the sm_70 image.
- `a97fe55c7b4d` — q4lite: the VRAM reserve of a start with the MTP drafter follows the chunk, the context and the slots (CUDA and HIP).
- `de8d8c508ecf` — q4lite + spec: C1 structured-output drafting, opt-in (MTP tail refresh, gated MTP chain).

## Task for Claude Code

1. Check whether these sm_70 fixes exist in / apply to the deployed v0.1.41 line, or whether testing means moving to the newer engine line (0.1.75.x / main `209be8e6`). Do NOT change llama-swap's live config for the test.
2. Build the candidate in a testable way (separate checkout/binary; live Strata stays untouched until a decision).
3. A/B before/after on the V100: decode tok/s + prefill tok/s on the usual coder workload, plus a HumanEval spot-check (greedy, thinking off). Test prompt lengths of 8+ tokens specifically — that is what `07e17e75` fixes.
4. Also measure decode with `STRATA_Q4_D_HC` unset (default off below sm_75) vs `=1` — does the hyper-connection change affect V100 decode speed, or only correctness?
5. Adopt only if better. ROLL BACK to `fb58e0d` (v0.1.41) if slower or worse, and report the numbers either way.
