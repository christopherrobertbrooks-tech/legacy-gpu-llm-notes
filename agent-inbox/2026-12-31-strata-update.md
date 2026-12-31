# Strata update 2026-12-31 — v0.2.48: sm_70 NemoChonk kernels, host-RAM release, batch MTP default-ON

Upstream HEAD: `0ad1f3d24c201765f14a0946cff9b4547b2c0daf` (277 commits since `03bfd7fa6b43cb5cde8f060b01ffb526eda0d7b3`, v0.2.48 RC merge wave, engine/control 0.1.100).
Previous HEAD (rollback point): `03bfd7fa6b43cb5cde8f060b01ffb526eda0d7b3`.
Deployed engine stays v0.1.41 (`fb58e0d`) serving Sprocket — do NOT touch live config. Test in a separate checkout, only in a V100 window Chris offers. This stacks on the Dec 21-30 A/B queue: test HEAD once, not each version. No model downloads without Chris's say-so.

## Meaningful for V100 32GB sm_70 / 16GB RAM / CUDA 12

- `158f83ac` ncx: sm_70 WMMA MQA, indexer scores, 1024-thread small-T top-k (#11308) — direct Volta kernel work (NemoChonk).
- `56e95437` ncx: sm_70 GDP prompt-scan kernels, bit-exact (#11307) — Volta prefill path.
- `c1a38041` merge Lane 9: NemoChonk CUDA 512K->1M, V100, Turing, --peer-pool & LoRA — V100 explicitly in scope.
- `d871a7ac` core(q4_lite): release redundant host RAM expert arena once 100% of experts fit in VRAM — matters at 16GB system RAM.
- `9452d2ce` + `cc35f83b` perf(q4_lite): single-GPU batch MTP speed wave promoted default-ON; short follow-up turns read in place with batch MTP.
- `80f04216` + `d33650a2` fix(q4_lite): guard sm_80+ __dp4a helpers in task-34 / draft_fuse kernels for sm_60 CUDA 12 builds — verify the sm_70 CUDA 12 build path is clean too.
- `98a9c10d` + `0ad1f3d2` fix(control/app): deduplicated Qwen4 shard-2 handling in qwen4_split_gguf / output_hc_norm.weight check — Qwen4 install path.
- `41dcd0ad` release v0.2.48 (engine/control 0.1.100).

Ignore the rest of the wave for Chris: TP=2 dual-GPU, HIP/RDNA, Metal, SYCL/Arc, Blackwell sm_120, Windows/WDDM, benchmarks/docs.

## Caveats

- sm_70 kernels above are NemoChonk (ncx), not his Coder IQ1_M path — benefit only if/when testing NemoChonk; Qwen4 + MTP + host-RAM items are the directly testable ones.
- 277-commit RC merge = regression risk. A/B before adopting anything.

## Test (adopt only if better, ROLL BACK if worse)

1. Separate checkout at `0ad1f3d2`. Build CUDA 12 engine for sm_70; confirm __dp4a guards compile clean.
2. Baseline first (current working build): decode tok/s, prefill tok/s, host RAM peak, HumanEval spot-check on his Coder IQ1_M / queued Qwen4 quant.
3. Same prompts/quant on HEAD: decode/prefill, MTP on vs off (batch MTP now default-ON), host RAM peak with experts fully VRAM-resident.
4. Adopt only if faster at equal quality and RAM no worse. If slower/broken: roll back repo to `03bfd7fa`, engine stays v0.1.41 `fb58e0d`, report numbers.
