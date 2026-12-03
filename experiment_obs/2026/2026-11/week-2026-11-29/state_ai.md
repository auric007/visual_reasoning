# Week of 2026-11-29 — AI state

Author: AI agent (Codex). Human companion: [state.md](state.md).

## 2026-12-02 — Cartosat external GT-box baseline

The fixed `C1_class_only` checkpoint was evaluated without tuning on all 3,933 scored Cartosat v5.1 GT boxes across 15 scenes. Full-cohort radar P/R/F1 is .044/.533/.082 and missile is .082/.629/.146. Precision is poor because 172 non-radar objects were accepted as radar and 245 non-missile objects as missile. Most target objects overlap POC-training footprints; among the cleaner but very small 5-radar/2-missile subset, all were missed. See [EXP-2026-12-02-01](experiments/EXP-2026-12-02-01-cartosat-gtbox-c1/record_ai.md). A later Stage1-box run is not yet performed.

## 2026-12-02 — UP42-matched diagnostic and explicit-confuser training

The fixed C1 preprocessing comparison on the intended ten scenes completed. UP42-matched imagery improved binary radar-or-missile F1 from .165 to .242 (32/312/12 TP/FP/FN to 36/217/8), while `other` recall fell from .856 to .713. This is test-selected diagnostic evidence.

The researcher then authorized an eleven-output class-only adapter and explicitly allowed external train/test geographic exposure to optimize the ten-scene number. Experiment 19 is active: its validated plan has 8,273 unique training rows, 982 source-scene dev rows, and an 11,000-row balanced epoch. Crop rendering, V0 text+merger LoRA training, and subsequent dev/test GT-box evaluation are queued in detached sessions. Any eventual ten-scene metric must be labelled exposure-contaminated. V1 top-four vision adaptation remains the next controlled arm after V0.

The initial V0 attempt stopped at step 530 on a 2,512-token paired crop because the collator cap was 2,048. The largest dataset pair was then measured at 2,606 tokens, the cap was raised to 3,072, mandatory largest-pair preflight passed, and training resumed from checkpoint 500. This is a recovered running experiment, not a completed result.

The recovered V0 later completed, but it failed on Cartosat despite reasonable source-dev results. Dev binary radar/missile P/R/F1 was .705/.835/.764; on all 2,872 ten-scene test GT boxes, predictions collapsed to 2,855 background, 16 arty and one other, yielding zero radar/missile recall. The result is complete and negative. V1 vision-LoRA must not auto-start; first isolate the train/dev-versus-Cartosat cue mismatch.

The primary failure cause is now established: visible IDs embedded in pixels were perfectly class-correlated (`e...` for every non-background train/dev crop, `n...` for every background crop), and all test crops used `n...`. The model learned the shortcut `n -> background`. A rerun requires class-independent rendering and a pixel-overlay leakage check; vision adaptation is not the remedy for this failed corpus.
