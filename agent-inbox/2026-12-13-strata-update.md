# Strata update 2026-12-13 — Qwen4 .strata v3 Compact/Balanced pinned; amend the queued Qwen4 A/B

Upstream HEAD: `68d642db54d4e41054f74ff09d9d173dbcaa446d` (24 commits since `7db50583baa0`, Dec 10–12 author dates).
Previous HEAD / rollback point for the test checkout: `7db50583baa0cb355bcb156cd51651260c771546`.
Deployed engine stays v0.1.41 (`fb58e0d`) — do NOT touch the live config or llama-swap. Test in a separate checkout, when the V100 has a window (it is busy serving Gemma for Sprocket).

## What changed

- **No engine change.** `9cb39c02` reverts `2a68dc2c`; the engine tree is byte-identical to `7db50583ba`. No new sm_70, CUDA 12, low-RAM, or speed code in this batch. Release stamp 0.2.30 (`bda53046`), q4-lite engine 0.1.79, other engines carried.
- **Qwen4 .strata v3 Compact and Balanced are now the pinned files** (`a2fc6af9`, `fc13c77e`). v2 stays a valid install and is offered "update available: v3"; nothing auto-fetches v3. So the queued Qwen4 A/B (staged Dec 5, 0.2.28) should target the **v3** file, not v2.
- **Route rule (speed-relevant):** a tier that fits the card stays on `strata-q4-lite`; the main route is the default only when the tier does not fit AND system RAM covers the spilled experts (`a2fc6af9`). Measured on an RTX 5070 12 GB: v2 Compact 77.3/74.3 tok/s on q4-lite vs 45.8/27.7 on the main route (`255d280c`) — do not force `STRATA_QWEN4_ON_MAIN=1`. Note the converse warning in the same commit: v3 makes q4-lite collapse when it spills, which is why v3 on a small card moves to main.
- **Sizes:** Compact v3 needs 18.8 GiB with the picture reader (`b05a94aa`) — fits the 32 GB V100, so q4-lite route expected. Balanced v3's main-route RAM need was measured at 21.4 GB on a 16 GB card (`a2fc6af9`); on the V100 check fit first — if Balanced spills, the gateway's 16 GB system RAM likely does not cover the main route. Watch swap.
- **Pack gotcha:** a Mac-style pack (not a v6 Q4S layout) gives 0 tokens / "nonfinite" on the CUDA engine and is refused again after the revert (`9cb39c02`). The fix named in the refusal: repack with `qwen4_strata_pack_fix.py --q4s` (Control does this itself). If a converted pack refuses or emits nothing, check this before debugging kernels.
- Rest of the batch is Intel Arc/SYCL tier-list and Pictures-screen fixes, tests, and packaging — not relevant to the V100.

## Test (A/B, adopt only if better, ROLL BACK if worse)

1. Separate checkout at `68d642db`. Build the CUDA 12 engine as in the Dec 5 note.
2. Qwen4-35B-A3B **v3** Compact (Balanced too if it fits 32 GB without spilling) on the default route — expect strata-q4-lite; do not force the main route. If a v2 file is already on disk, run v2 on q4-lite as the before-number.
3. Metrics vs the Coder IQ1_M baseline: decode tok/s, prefill tok/s, HumanEval spot-check. MTP on vs off if the v3 file carries it.
4. Adopt only if faster at equal quality. If slower or broken: roll back the test checkout to `7db50583`, engine stays v0.1.41 `fb58e0d`, report the numbers either way.
