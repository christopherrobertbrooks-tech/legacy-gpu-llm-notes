# Strata update 2026-12-16 — A/B test, roll back if worse

For Claude Code on ember-gateway. Chris's call on timing: V100 is serving Sprocket (Gemma 4 26B MoE) — only test in a window Chris offers. Do not disturb the live serve / llama-swap config.

## What landed (Niko1221/Strata, HEAD 4f07a6b1821d, releases 0.2.32 + 0.2.33 since a88dd1868894, 223 commits)

- `b649fdd` DFlash2 by name on Pascal/Volta (sm_60/61/70) for Qwen4. Upstream V100 measurement (GSQ-RCO-Q4_K_S, 0.1.81 cuda12 q4-lite): +3.5% / +0.7% after 4K prompt, -8% at 16K; greedy ids identical plain/MTP/DFlash2. Auto unchanged (MTP/plain) — DFlash2 is opt-in by name only.
- `eb0928` + `926a872` Calibrated STRP v1 expert profile published/migrated on CUDA GGUF installs, on by default. Off switch: `STRATA_QWEN4_STRP_PROFILE=0` (uniform profile). Existing custom profile never touched.
- `c3ae105` Main route on NVIDIA starts with `STRATA_NATIVE_DENSE_ARENA=1`: one VRAM slab for dense projections, ~574 MiB back to expert cache (5763 -> 6274 slots on 12 GB 3060, decode even there).
- `843c1db` / `f8ae451` Beside the page-locked Q4S tier the PCIe share stays automatic (`STRATA_Q4S_TIER_PCIE=1` forces 1; `=auto`): 16 GB PC +7..+15%, PCIe 3.0 at 0.5 share 14-26% faster than forced 1. Relevant here: 16 GB RAM, V100 on PCIe 3.0 x4.
- `0b2ab2` / `c3d64b` cuda12 build fix: sm_80 Q8_0 prompt kernel compiles as trap below sm_80 (sm_60/61/70); launcher still cc>=80 only. No V100 runtime change expected — just unblocks cuda12 builds.
- `a6c5aca` One engine: Qwen4 .strata tiers run on main `strata` on NVIDIA; strata-q4-lite retired on CUDA (saved q4-lite configs keep running until moved). `2e6c071`: Drafting Auto now follows the plan at start — a tier that spills (e.g. Ultra on a card that can't hold it) starts plain, no MTP.
- `96ee381` / `99c01cf` ISTA-DASLab GSQ-RCO kquants (Q3_K_XXS, Q3_K, Q3_K_XL, Q4_K_S) now public and offered (engine >=0.1.81). Q3_K_XXS shard1 14.46 GB, Q3_K 16.61 GB.

Rest: RTX 30 sm_86, AMD/R9700, Mac/Metal, SYCL/Arc, Windows, CI/tests, settings register.

## Test plan (testable pull, not live)

1. Record current working commit first. Deployed Strata is v0.1.41 (`fb58e0d`) per Chris's notes — verify on the gateway and use the verified SHA as the exact rollback point. If it differs, write the real one in your report.
2. Pull/build the new code in a separate checkout/build dir (cuda12 engine, sm_70). Do not replace the live binary/config until A/B passes.
3. Baseline first, same model/prompts/settings, greedy: decode tok/s + prefill at ~4K and ~16K context, MTP on (current default). HumanEval spot-check subset if time allows.
4. A/B arms, one variable at a time:
   a. DFlash2 by name vs MTP (Qwen4 build Chris would actually run) at 4K and 16K. Expect small 4K gain, 16K loss per upstream — confirm ids identical.
   b. STRP calibrated profile on (default) vs `STRATA_QWEN4_STRP_PROFILE=0`.
   c. If testing a spilling Qwen4 tier: dense arena on/off and PCIe share auto vs forced 1; watch expert-cache slots + decode.
5. Adopt only arms that are faster with identical greedy ids (or HumanEval spot-check not worse). ROLL BACK to the verified current commit (`fb58e0d` if confirmed) if slower, ids differ, OOM, or load breaks — restore exact prior binary/config and confirm the live serve is healthy.
6. Report numbers (before/after tok/s, context, model, flags) back in the notes repo. No upstream post without Chris's per-post review.
