# Strata update A/B — 2026-12-15

From the daily Strata watch. 24 commits since 53f58154dc32 (2026-12-14 check);
HEAD now a88dd1868894. Most were RDNA2/HIP, Windows, SYCL, settings-register
noise. Three matter for the V100 (sm_70, CUDA 12, 16GB RAM, low-RAM, Coder IQ1_M):

- `48012a7f093e` Merge #9141: consolidated CUDA Tier-1/Tier-2, VRAM
  reclamation, serving stack. VRAM reclamation is the part to verify on
  32GB / low-RAM.
- `53a96334b892` prefill: skip the dead FP32 m.mixed write on half 0 by
  default again (v0.2.31 rule). #9141 had reintroduced the write on the
  default path — a prompt-processing slowdown with no output change; this
  restores the bit-exact skip.
- `92c938228968` setup: a `--gguf-file mtp=PATH` is not an explicit MTP
  sidecar. Prevents a folder scan from packing a possibly-wrong MTP GGUF
  as the drafter and keeping MTP Auto on where Auto would turn it off.

Also noted, not actioned: `5cad43a51fdf` explicit `--draft-tap output` now
passed through for DFlash2; `1066512bec88` fused_gr ssp lock now CUDA >= 13.2
only (sm_80+ kernel, not the V100).

## Task

Only when Chris gives a window — the V100 is serving Gemma 4 26B MoE for
Sprocket; do not take the card unprompted, and do not change llama-swap's
live config for the test.

1. Current working/deployed commit: v0.1.41 (fb58e0d). Previous watch HEAD:
   53f58154dc32c889d34be7ccd2a0985fc4fa97c7. Rollback target is exact:
   fb58e0d for the deployed build.
2. Pull/build a88dd1868894 in a testable way (separate build dir, CUDA 12
   engine, sm_70), leaving the deployed build untouched.
3. A/B before/after on Coder IQ1_M low-RAM: prefill tok/s (the 53a96334
   change), decode tok/s, VRAM/RAM footprint at load (the #9141 VRAM
   reclamation), and a HumanEval spot-check (greedy, thinking off).
4. If a Qwen4 MTP test is run in the same window, confirm the sidecar
   picked is the intended one (92c93822).
5. Adopt only if better or equal-with-lower-footprint. ROLL BACK to
   fb58e0d if slower, wrong-output, or heavier. Report numbers either way.
