# Strata update 2026-11-28 — 0.2.23: DFlash 2 + hardware dp4a land on the V100

Upstream HEAD: `4560d03793482ef367294cfbd86a4df8d5679e72` ("release prep 0.2.23").
255 commits since last check (`c234774`). The meaningful ones are all V100 / sm_70.

## What changed (V100-relevant)

1. **`3886fe6` — DFlash 2 now runs on sm_60/61/70/75 (was refused below sm_80).**
   FP32 matrices, dp4a head screen on sm_60. Measured on V100, SQ-20 v2, DFlash 2 vs
   shipped DSpark decode tok/s: prose 66.0 vs 47.0, json 130 vs 93, code 118 vs 113.
   Caveat: a 4K document is SLOWER than DSpark on V100 (61 vs 87 tok/s).
2. **`c8613a0` — dp4a_i8 uses the hardware dp4a on sm_70 (was emulated).**
   Measured on V100: IQ3_S plain decode 70.0 -> 74.5 tok/s; DFlash 2 decode prose
   66.9 -> 70.7, json 128.8 -> 133.8, tool 87.5 -> 91.7. Bit-identical tokens.
3. **`04c94cb` / `f78e234` / `50d9661` / `72f18fa` — drafter rule for below-sm_80.**
   Hybrid V100 never gets the default drafter; a fully resident V100 32GB keeps
   drafting but goes plain from 3072 tokens of context (V100 -7% at 4K, -10% at 8K
   with DFlash 2). Also fixes the plain-step cut actually taking effect, and an
   OOM guard for --parallel 4 on below-sm_80 cards.
4. **`a1df145` — CUDA graph double-destroy crash fix.** When graph instantiate fails
   for lack of memory the engine died on the next top-k with "CUDA error 1 ...
   invalid argument". Hits the shipped default path. VRAM-tight trigger — our setup.
5. **Secondary, no action unless Chris asks:**
   - `d213292` / `484a020` — new model family Ornith-1.5-35B-A3B (Q4_K_M/Q5_K_M/Q6_K/Q8_0
     GGUFs, Qwen3.6 arch). Unmeasured by the author; 35B is above his usual 26B ceiling.
   - `e28d922` — custom builds: own .gguf/.strata files (incl. other makers' quants of
     Qwen3.8-Flash-Next) usable in place under their own name.

## What to do

- FIRST: record the current checkout HEAD (`git rev-parse HEAD`) before pulling anything.
  Last-known deployed is v0.1.41 (`fb58e0d`) — verify on the gateway, do not assume.
- Test in a scratch checkout/branch. Do NOT touch the live serve config or llama-swap's
  live config. Live serving stays on the deployed build until a test says otherwise.
- KEY QUESTION first: do these inkling2-cuda changes touch the Coder / Qwen3.8-Flash-Next
  path at all, or only Inkling-2-Mini (SQ-20)? All upstream V100 numbers above are on
  SQ-20 v2 / GSQ-RCO IQ3_S. If the Coder path is untouched, report that and stop —
  do not adopt an engine change for Coder on Inkling numbers.
- If the Coder path IS affected: A/B decode benchmark before/after on the V100
  (prose / code / json prompts, short + 4K document; note the 4K-doc DFlash 2 caveat),
  plus prefill spot-check and a small HumanEval spot-check if decode moves.
- Adopt ONLY if better. ROLL BACK to the pre-pull HEAD if slower or tokens change
  unexpectedly. Report the before/after numbers plainly.
