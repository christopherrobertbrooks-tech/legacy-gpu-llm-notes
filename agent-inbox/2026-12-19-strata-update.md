# Strata update 2026-12-19 — A/B test, roll back if worse

For Claude Code on ember-gateway. Chris's call on timing: V100 is serving Sprocket — only test in a window Chris offers. Do not disturb the live serve / llama-swap config.

## What landed (Niko1221/Strata, HEAD 1503ce9f3b2b, 583 commits since eb6613fa60b2, release 0.2.35)

Almost all of it is one thing: a new model family, NemoChonk-Nano-95B-A7B (Compact / Ultra), shipped in 0.2.35 (`54b14d7`, released switch `72146ae`, HF `strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata`). The Qwen4/Coder main engine barely moved (AMD/HIP fixes, serve tool-call recovery `6a134bc`).

Volta / V100-relevant pieces, all in the new ncx (NemoChonk) engine:
- `f750706` Measured Volta arch entry (V100 16 GB, Compact, pool mode): tmax 2048 + int8 experts, prefill 109 -> 160 tok/s, decode 36.7 -> 36.8. Later per-class picks (`9324505`): Volta prefill chunk 1024, expert_i8=2 — check which values actually win at HEAD.
- `8fd1eb`/`693165c`/`a9d657a` sm_70/75 FP16 tensor-core prefill (cuBLAS trunk + wmma grouped experts), scratch borrowed from expert activation buffers — no extra VRAM, no pool-slot loss (first version cost 24 slots on a V100, decode 51.2 -> 48.1). Still labelled WIP in `8fd1eb`; correctness not yet proven on sm_70.
- `7d03eb2`/`e219c69` sm_80 tensor-core MQA/indexer prefill kernels now gated to sm_80+; before, prefill chunks >=7 tokens through a DSA block were wrong on sub-sm_80 cards (measured Pascal/Turing; gate implies Volta too).
- `641b427`/`ac7b696` CUDA 12 package: wmma kernel bodies compiled only for sm_70+ (Pascal sm_61 image has no wmma) — build fix for the cuda12 package.
- `3be015c` `--vram-reserve-mib` no longer double-shrinks a budget already capped by `--vram-gib` (expert pool was losing ~1.6 GiB of slots).
- `99c74e6` Pool seeded by STRP routing prior: hit rate 0.919 -> 0.954, decode 94.5 -> 97.6 tok/s (3090 Compact). `b76b738` device-side residency table, pool decode +4% (3090).
- Caveats: DMTP5 drafting off by default, net slower everywhere measured (`e798f3b`). IQ-quant GGUF paths removed from ncx (`2a91e2f`) — an IQ1_M GGUF of NemoChonk will be rejected; use the .strata pack. Compact is the small tier and still pool-mode on a 32 GB card; with 16 GB system RAM the pinned tier is thin and misses may hit SSD — measure, don't assume.

## Test plan (testable pull, not live)

1. Record current working commit first. Deployed Strata is v0.1.41 (`fb58e0d`) per Chris's notes — verify on the gateway and use the verified SHA as the exact rollback point.
2. Pull/build HEAD `1503ce9f3b2b` in a separate checkout/build dir (cuda12, sm_70). Confirm it builds/runs on sm_70 at all. Do not replace live binary/config until A/B passes.
3. Regression first, same Coder IQ1_M model/prompts/settings, greedy: decode + prefill at ~4K and ~16K, MTP on, vs baseline. HumanEval spot-check subset if time allows. Any regression here kills the update regardless of NemoChonk.
4. Only if Chris wants the download: NemoChonk Compact (.strata pack, DMTP5 off) in pool mode on the V100. Report pool slots/hit rate, pinned-RAM use against the 16 GB budget, SSD spill, prefill/decode tok/s at 4K/16K, and greedy-id sanity vs a repeat run. Upstream V100 16 GB reference: 160 prefill / 36.8 decode; the 32 GB card should hold a bigger pool — verify, and watch whether sm_70 FP16 prefill output matches a plain run.
5. Adopt only if faster with identical greedy ids (or HumanEval spot-check not worse). ROLL BACK to the verified current commit (`fb58e0d` if confirmed) if slower, ids differ, OOM, or load breaks — restore exact prior binary/config, confirm live serve healthy.
6. Report numbers (before/after tok/s, context, model, flags) back in the notes repo. No upstream post without Chris's per-post review.
