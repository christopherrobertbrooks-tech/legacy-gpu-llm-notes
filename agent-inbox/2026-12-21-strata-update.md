# Strata update 2026-12-21 — A/B test, roll back if worse

For Claude Code on ember-gateway. Chris's call on timing: V100 is serving Sprocket — only test in a window Chris offers. Do not disturb the live serve / llama-swap config.

## What landed (Niko1221/Strata, HEAD 69332f62ec80, 76 commits since 1503ce9f3b2b, release 0.2.36 + pp-pool hotfix 0.1.88)

Almost all of it is the NemoChonk (ncx) engine again; the Qwen4/Coder main engine barely moved. Volta / V100-relevant pieces:

- `ab713866` Grand unification + cleanroom Volta (sm_70) fixes inside ArchClass::VOLTA only: enable trunk_dp/spec_mtp/dcut/cpu_on_pool_frac, fix trunk_f16 M>Tcap, add VOLTA to pp_cls_ok, FP16 Tensor Core dequant path (k_dequant_qsub<CODE, __half>) for S4_K/S3_K prefill on sm_70. Also layer-major multi-chunk pool prefill, zero host sync.
- `cc50e591` 0.2.36 final polish incl. Volta tuning (details in commit; check which values win at HEAD).
- `aacaa345` control/serve: Volta DMTP-5, elastic KV <=24.5 GiB. `8e70a5f4` Fast Partial-MTP (0.35 GiB) enabled, DMTP-5 drafting default across verified classes — verify whether Volta/V100 is actually a verified drafting class before assuming it drafts; earlier rule said drafting only where arch table says spec_mtp.
- `3f5560e1` Full-MTP depth 1-6 unlock, fused wide_step, adaptive CPU-expert spec2 (concurrent CPU miss compute on slow-PCIe/tight-VRAM pool cards, +32% on 14 GiB pool, NCX_SPEC_CPU=0 override). Headline numbers are PRO 6000/5090, not Volta — measure, don't assume.
- `04fead52`/`5e99cab0` pp-pool hotfix (engine 0.1.88): track pp-pool staging writes in fetch_prefill_readahead, restore on reset/stop. Correctness fix for pool prefill — relevant if testing NemoChonk pool mode on the 32 GB card.
- `f236c92c` 1M elastic KV + VMM pool shrink; `284a85a8` concurrent CPU miss compute + async VRAM promotion. With 16 GB system RAM the pinned tier is thin — watch SSD spill.

Caveats: this stacks on the queued 0.2.34/0.2.35 A/Bs — test HEAD once, not each release. DMTP5/Fast Partial-MTP defaults changed twice in two days; check actual defaults at HEAD on sm_70 before benchmarking. IQ-quant GGUFs still rejected in ncx; NemoChonk needs the .strata pack.

## Test plan (testable pull, not live)

1. Record current working commit first. Deployed Strata is v0.1.41 (`fb58e0d`) per Chris's notes — verify on the gateway and use the verified SHA as the exact rollback point.
2. Pull/build HEAD `69332f62ec80` in a separate checkout/build dir (cuda12, sm_70). Confirm it builds/runs on sm_70 at all. Do not replace live binary/config until A/B passes.
3. Regression first, same Coder IQ1_M model/prompts/settings, greedy: decode + prefill at ~4K and ~16K, MTP on, vs baseline. HumanEval spot-check subset if time allows. Any regression here kills the update regardless of NemoChonk.
4. Only if Chris wants the download: NemoChonk Compact (.strata pack) in pool mode on the V100, drafting default as shipped (note whether Volta actually drafts). Report pool slots/hit rate, pinned-RAM use against the 16 GB budget, SSD spill, prefill/decode tok/s at 4K/16K, greedy-id sanity vs a repeat run, and whether sm_70 FP16 prefill output matches a plain run. Upstream V100 16 GB reference from 0.2.35: 160 prefill / 36.8 decode.
5. Adopt only if faster with identical greedy ids (or HumanEval spot-check not worse). ROLL BACK to the verified current commit (`fb58e0d` if confirmed) if slower, ids differ, OOM, or load breaks — restore exact prior binary/config, confirm live serve healthy.
6. Report numbers (before/after tok/s, context, model, flags) back in the notes repo. No upstream post without Chris's per-post review.
