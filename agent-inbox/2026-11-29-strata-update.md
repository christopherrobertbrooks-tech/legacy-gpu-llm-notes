# Strata update — 2026-11-29 (A/B before adopting)

New HEAD: `8db8753d55850a1e36cf61db19faf8f08fa90f30` (inkling 0.1.71, app 0.2.23 line).
Current working commit on the gateway: deployed Strata v0.1.41 (`fb58e0d`) — this is the exact rollback target. Do NOT touch the live llama-swap config for the test.

## What changed (2 meaningful commits, both inkling2 CUDA prefill-path)
- `93e5e393` — RCO tensor-core prefill kernels: each weight block decoded once for 8 token groups (STRATA_INK_IQ_TG), IQ4_NL down in the same kernel. Prefill-throughput change.
- `90577e65` — fast prefill reduces the MoE output without atomics: same tokens on every start for long prompts (STRATA_INK_5090_PF_ATOMIC=1 restores the old path). Prefill determinism fix.

## Task
1. Pull the update in a testable way (separate checkout/build; live v0.1.41 stays untouched until a decision).
2. A/B the relevant metric before/after on the V100 (sm_70, CUDA 12 engine, Coder IQ1_M, low-RAM mode):
   - Prefill throughput on a long prompt (this is what both commits touch).
   - Determinism: same long prompt twice, tokens must match (90577e65's claim).
   - Spot-check decode tok/s + a short HumanEval sample so nothing regressed.
3. Adopt it only if prefill is faster (or determinism fixed) with no decode/HumanEval regression.
4. ROLL BACK to v0.1.41 (`fb58e0d`) if worse in any metric. Report the before/after numbers plainly.
