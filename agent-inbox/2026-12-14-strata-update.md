# Strata update 2026-12-14 — new pickable Qwen4 GGUF quants, MTP/Load fixes (0.2.31); optional extra arm for the queued Qwen4 A/B

Upstream HEAD: `53f58154dc32c889d34be7ccd2a0985fc4fa97c7` (38 commits since `68d642db54d4`, Dec 12–13 author dates).
Previous HEAD / rollback point for the test checkout: `68d642db54d4e41054f74ff09d9d173dbcaa446d`.
Deployed engine stays v0.1.41 (`fb58e0d`) — do NOT touch the live config or llama-swap. Test in a separate checkout, when the V100 has a window (it is busy serving Gemma for Sprocket).

## What changed

- **No sm_70 / CUDA 12 / low-RAM / decode-speed engine code in this batch** (by commit message): it is setup, Control, catalog, download, and tests. Release stamp 0.2.31 (`7275c58d`, Control 0.1.80).
- **New pickable Qwen4-35B-A3B GGUF builds** (app gate 0.2.31): Unsloth UD-Q4_K_M (`b1b14f2e`, gate `8820fa29`); SC117's two abliterated GSQ-RCO builds (`c164d2c0`); UkisAI's Swift fine-tune GSQ-RCO builds at IQ2_S, Q2_K_XL, IQ3_XXS, IQ3_S (`8441b21f`, `46371cbc`). The GSQ-RCO files share ISTA's tensor tables, carry the MTP draft layer in shard 1, and use a Q8_0 PLE table. Sizes/RAM needs on the V100 are NOT stated in the commits — check fit against 32 GB VRAM and the gateway's 16 GB system RAM before downloading; watch swap if experts spill.
- **MTP fixes:** `DRAFTING=mtp` builds the Qwen4 draft layer at first install (`3cb24d15`); a custom Qwen4 GGUF launch keeps its saved MTP drafter (`9fb825b4`). Relevant if a GGUF arm is tested — an MTP on/off comparison is only valid if the drafter actually survives the launch.
- **Load just loads:** Control now reads a Qwen4 .strata tier's `--max-ctx`, so Load on an unchanged tier no longer re-runs setup, rewrites the run config, or fetches a newer engine (`89653959`; picture-setting exception `53f58154`, budget preserved `d7dc4cb8`). This removes a mid-A/B variable: the engine under test should now stay put between loads.
- Downloads: ModelScope mirrors for Qwen4 .strata files (`f7299605` et al.) and parallel ranged download for engine/Control packages (`56c227d1`) — fetch speed only, no inference effect.

## Test (A/B, adopt only if better, ROLL BACK if worse)

1. Primary queued test is unchanged: Qwen4 v3 Compact (Balanced if it fits) vs the Coder IQ1_M baseline, per the 2026-12-13 note, in a separate checkout now at `53f58154`.
2. Optional extra arm, only if Chris wants it and the size fits: one new GGUF quant — Swift IQ2_S (smallest) or UD-Q4_K_M (highest quality) — same metrics: decode tok/s, prefill tok/s, HumanEval spot-check, MTP on vs off (verify the drafter loaded). Check VRAM + system RAM/swap during the run; low-RAM mode behavior is part of the result.
3. Adopt only if faster at equal quality. If slower or broken: roll back the test checkout to `68d642db`, engine stays v0.1.41 `fb58e0d`, report the numbers either way.
