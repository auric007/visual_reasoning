# EXP-2026-12-03-01 — AI experiment record

Author: AI agent (Codex). Human companion: [record.md](record.md).

## Authorization and question

The researcher authorized an eleven-output class-only Qwen3-VL run to reduce radar/missile false acceptance by learning explicit confusers. Outputs are radar, missile, military-support-vehicle, smallvehicle, camo, logistic, tank, arty, aerial, other and background.

The ten listed Cartosat scenes remain the score set and five Cartosat scenes are direct training data. External POC/UP42 geographic duplicates and test exposure are explicitly allowed for this best-number run. Therefore the final score is an exposure-contaminated diagnostic, not unseen-site generalization.

## Data and recipe

| Split | Rows | Notes |
|---|---:|---|
| source candidates | 68,649 | annotated objects after source Delete filtering |
| unique train | 8,273 | includes all 1,061 five-scene Cartosat training objects |
| scene-separated source dev | 982 | no source-scene overlap with unique train |
| balanced training epoch | 11,000 | 1,000 rows per output via deterministic oversampling |

V0 uses Qwen3-VL-8B-Instruct, paired close/context images, class-only answer+EOS supervision, text and visual-merger LoRA r8/alpha16, frozen vision blocks, LR 1e-4, batch 1 × accumulation 8, seed 20261202 and one epoch.

## Status

Dataset rendering, V0 preflight/training and dev/test evaluation are queued in detached tmux sessions `cartosat_explicit11_build`, `cartosat_explicit11_v0` and `cartosat_explicit11_eval`. At the last observed milestone, rendering had reached 300/796 training scenes. No training metric or evaluation result is yet claimed.

Original artifacts: `/sfs/vlm_qwen/experiments/2026-12-02/19_cartosat_explicit_confuser_sft/`.

### Active execution milestone

The data build completed successfully. Exact 11-class answer+EOS masks passed, with 1,036–1,310 input tokens and no truncation. A one-step L40S smoke test passed at 17.8 GiB peak allocation. The full V0 run is active at 9/1,375 steps; early median throughput is 4.83 seconds per optimizer step and the early training-only ETA is 1.83 hours. Dev and ten-scene evaluation remain queued. No evaluation result is yet claimed.

### Failure and recovery

The initial full run stopped at step 530 because a large crop pair required 2,512 multimodal prompt tokens under a 2,048-token collator cap. This explicit processor error was not an OOM. The largest fixed-dataset pair was independently measured at 2,606 total tokens. The cap was raised to 3,072, the largest pair was added to mandatory preflight, and all class+EOS checks passed. Training resumed from `checkpoint-500` and advanced beyond that checkpoint; dev/test evaluation was requeued. No completed score is yet claimed.

## Completed outcome

V0 completed 1,375 steps and both evaluations completed with valid answer tags on every row.

| Evaluation | N | Accuracy | Macro-F1 | Binary target P/R/F1 |
|---|---:|---:|---:|---|
| source-scene dev | 982 | .553 | .571 | .705/.835/.764 |
| ten-scene Cartosat test | 2,872 | .000 | .000 | undefined/.000/.000 |

Test predictions were background 2,855, arty 16 and other 1. Radar and missile each had zero predictions and zero true positives; all 44 target GT candidates became background. This is a real generated-output collapse, not parser failure, because all 2,872 outputs used valid answer tags. Exact cause remains unknown; a domain/background-shortcut mismatch is plausible but unproven. Do not promote this adapter or automatically start V1 from it.

## Root cause established after completion

The actual rendered identifier was class-correlated. All 7,873 non-background unique training images used a visible `e...` banner; all 400 background training images used visible `n...` banners. Dev preserved the same separation (902 `e...` non-background, 80 `n...` background), while every one of the 2,872 Cartosat test images used an `n...` banner. The renderer writes the identifier directly into the top-left pixels. Thus `n -> background` was a perfect train/dev shortcut and explains the test collapse. This supersedes the earlier unknown-cause wording. The failed preflight did not test rendered-text/label independence.
