# Strata update 2026-12-18 — A/B test, roll back if worse

For Claude Code on ember-gateway. Chris's call on timing: V100 is serving Sprocket — only test in a window Chris offers. Do not disturb the live serve / llama-swap config.

## What landed (Niko1221/Strata, HEAD eb6613fa60b2, 219 commits since 4f07a6b1821d, release 0.2.34 / Control 0.1.84)

- `debef41` Release 0.2.34 (Control/engine 0.1.84).
- KQP (kquants-parallel, W=128 wide window) merged: `e97da67`, `728b1d2` (cuda wide kernels + lossless C1 Tree16), `8f029ca` (W=128 QSA, suffix-first MTP fast-skip), `180cb7f` (graphed ring MTP). BUT NVIDIA KQP default is measured sm_86/89/120 only, GGUF K-quant tiers only, single-chat only (`6e54df1`, `50e6c62`, `7b4fecf`); parallel KQP crashed at C16 on a 3090, and KQP on a .strata tier exits at first parallel admission. V100/sm_70 gets NO default — opt-in only, support unproven. Do not enable parallel KQP.
- `e06b82c`/`b9dca1c` `--lookup-max-t 12` for a single chat on a wide-window CUDA package (5070, KQP off: 107 -> 161 tok/s). Only relevant if a cuda12/sm_70 build actually carries W>8.
- `f001919` MtpDrafter captured-graph arrays sized for KQP widths (65) — fixes graph-exec overrun/crash at window >8. Required before any KQP trial.
- `2584b0f` DFlash2 gate judged on the selected NVIDIA card, not GPU 0. Directly relevant: gateway has V100 + 4070.
- `ad91cab`/`07796e8`/`e5e35d2` `STRATA_REPEATABLE` opt-in: same single-chat tokens regardless of RAM free at start (pinned complement sizing); sets --pcie-frac 0, STRATA_PREFILL_CPU_SHARE=0, STRATA_SPEC_FIXED=1, STRATA_ADAPT_OVERLAP=0, keeps adaptive swaps. Relevant to 16 GB RAM A/B repeatability; may cost speed.
- `4c67fc0` Learned expert profile reused when run config has --expert-profile-save.
- Rest: AMD/R9700/890M, Mac/Metal, B70/SYCL, Windows, app/UI, CI/tests.

## Test plan (testable pull, not live)

1. Record current working commit first. Deployed Strata is v0.1.41 (`fb58e0d`) per Chris's notes — verify on the gateway and use the verified SHA as the exact rollback point.
2. Pull/build in a separate checkout/build dir (cuda12, sm_70). First confirm it builds/runs on sm_70 at all; confirm whether the build is W=8 or W=128 and whether KQP switches do anything on sm_70. Do not replace live binary/config until A/B passes.
3. Baseline first, same model/prompts/settings, greedy: decode + prefill at ~4K and ~16K, MTP on. HumanEval spot-check subset if time allows.
4. A/B arms, one variable at a time:
   a. Plain 0.2.34 vs baseline (no KQP) — any regression?
   b. If W>8 on sm_70: single-chat `--lookup-max-t 12` vs default; KQP single-chat opt-in only if it runs, never parallel.
   c. DFlash2 by name with the V100 explicitly selected (4070 present) vs MTP.
   d. STRATA_REPEATABLE on/off: ids repeatable across RAM states? Speed cost?
5. Adopt only arms faster with identical greedy ids (or HumanEval spot-check not worse). ROLL BACK to the verified current commit (`fb58e0d` if confirmed) if slower, ids differ, OOM, or load breaks — restore exact prior binary/config, confirm live serve healthy.
6. Report numbers (before/after tok/s, context, model, flags) back in the notes repo. No upstream post without Chris's per-post review.
