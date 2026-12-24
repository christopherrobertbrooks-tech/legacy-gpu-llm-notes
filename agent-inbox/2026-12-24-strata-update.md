# Strata update 2026-12-24 — A/B queued, do not run until Chris offers a V100 window

Repo: Niko1221/Strata
Previous watch HEAD: 715c2c3b1d19d4b87b1a930e20a3286d25765d11
New HEAD: b931c30634583e5db46bb8ef95433b13d588c249
61 new commits; release 0.2.41 / engine 0.1.93 (1f5c5637).

This stacks on the Dec 21-23 queued A/Bs. Test HEAD once when Chris offers a window (V100 serves Sprocket — his call), not each daily increment separately. No new model download without his say-so.

## Meaningful for Chris (V100 32GB sm_70, 16GB RAM, low-RAM Coder IQ1_M)

- `0e524ca7` + `8dc4fa60` — NemoChonk exact Section 4 expert bytes (Compact 30.72 GiB) and `--ram-gib` rounded up to 0.01 GiB; prevents 0.04 GiB of experts staying pageable and keeping the slow CPU pool active.
- `abc8b28a` + `6a962e30` — NemoChonk GDP halo buffer sizing fix (11264 -> 16896, static_assert) and capture-safe halo pre-allocation in `Engine::load()`. Correctness fixes to have before any Compact test.
- `112694e6` — NCX: serialize pinned `h_emb_raw` reuse via `ev_emb_done`, fixing an async H2D race.
- `4cca9824` — unified startup pass: one whole-layer read feeds GPU cache and RAM complement. Load-time / low-RAM relevant.
- `974e0ff5` — fix `CpuMoeMissPool` mid-PCIe (10-20 GB/s) DMA-only threshold. Check which side of the threshold the V100-on-x4 link lands on; expert-miss behavior may change.
- `efa72cd3` — serve watchdog now beats during slow SSD parked-conversation spill I/O instead of timing out at 60 s.
- `81d0a6b5` — Glimmer sm_70 attn70 missing include fixed; Volta compiles cleanly with CUDA 12.8. (Other parts of that commit are sm_120/sm_80+ — ignore.) Only matters if Glimmer gets tested.
- Speculative, opt-in only: `dd7ea3e1` NCX lossless temp>0 speculative decoding via Target Direct Sample (`NCX_SPEC_SAMPLED=1`); `eb93110d` user_args `--spec` pin now applied even when base args omit `--spec`; `55033e3b` Glimmer `--draft-k 7` on CUDA. Test separately from defaults; greedy Coder path should be unaffected — verify that.

Rest: HIP/Metal/SYCL/Windows/web/i18n/docs/packaging — skipped.

## Test plan

1. Before pulling anything, record the exact currently-working commit SHA/version on ember-gateway (deployed engine was v0.1.41 per Chris's notes — verify on the box, do not assume). That recorded SHA is the rollback target. For this increment alone, rollback is 715c2c3b1d19d4b87b1a930e20a3286d25765d11.
2. Baseline first on the current build: Coder IQ1_M low-RAM decode/prefill tok/s, MTP acceptance, peak system RAM, startup/load time, HumanEval spot-check.
3. Pull b931c306 in a testable way (separate checkout/build, do not overwrite the working build), re-run the same measurements with identical flags/prompts.
4. Specifically check: startup time (4cca9824), expert-miss/CPU-pool behavior and decode (974e0ff5), parked-conversation spill/restore without watchdog timeout (efa72cd3), and that greedy output/MTP acceptance did not regress from the speculative changes.
5. NemoChonk Compact / Glimmer / DeepSeek tests only if Chris approves the download and the window; if run, check the `--ram-gib` rounding keeps the CPU pool off when RAM headroom covers it (0e524ca7).
6. Adopt only if equal or better on speed, RAM, and spot-check quality. ROLL BACK to the recorded working SHA if worse on any of them, and report numbers either way.
