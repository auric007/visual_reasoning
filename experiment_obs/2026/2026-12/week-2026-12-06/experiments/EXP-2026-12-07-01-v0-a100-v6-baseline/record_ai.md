# EXP-2026-12-07-01 — Clean V0 re-baseline on the A100 and the new cartosat_v6 test

Author: AI agent (Claude Code, Opus 5.5). Human companion: [record.md](record.md).

Status: **running** (launched 7 December 2026, 19:18 IST). Task ID: RN-20261207-claude-onboarding.

## Request and design

The researcher asked Claude to take over this project, approved deleting the listed disk items, said there is a new test set, and asked for the clean V0 baseline to be re-scored on the A100.

The new test set is `/sfs/data/lowres_poc/cartosat_v6/test`, split option 2, chosen by the researcher on 7 December 2026: 17 scenes, 5,292 scored GT objects, 22 radar and 51 missile. It contains the old 10 test scenes plus 7 never-used scenes. Training may use the 9 scenes in `cartosat_v6/train`.

Two questions, no training:

1. **GPU drift.** Does the fixed V0 adapter give the same answers on the A100 as it gave on the L40S, on exactly the same 2,872 input JPEGs from experiment 20?
2. **New baseline.** What does V0 score on the v6 17-scene test? Report all scenes, the old-10 subset and the new-7 subset.

This baseline is the comparison point for every later Cartosat arm.

## Setup

| Item | Value |
|---|---|
| Run directory | `/sfs/vlm_qwen/experiments/2026-12-07/25_v0_a100_v6_baseline/` |
| Code | Unversioned research root. Scripts `scripts/build_v6_test.py`, `scripts/evaluate.py`, `run_all.sh` |
| Model | Qwen3-VL-8B-Instruct + experiment 20 `V0_text_merger` LoRA (fixed) |
| Inference | Experiment 19 loop unchanged: 11-label prompt, greedy, max 32 new tokens, bf16, SDPA |
| GPU | NVIDIA A100 80GB PCIe (experiment 20 used an L40S) |
| v6 image recipe | v6 TIFF → metadata RGB → 2–98 % per-channel stretch → per-scene luminance match to UP42 anchors 32.91 / 92.18 / 183.51 → bilinear 2×. Same recipe as `cartosat_test/images2x_up42matched`, computed in memory |
| Crops | Experiment 16 `crop_render`: close padding 150, context padding 500 capped at 1024; cyan target, gray neighbours, no text |
| Rendering env | `/sfs/envs/yolo_models` (rasterio, cv2 4.13); model env `/sfs/envs/qwen_vl` |
| tmux | `vlm_exp25_v0_a100` |

## Pre-run checks

| Check | Result |
|---|---|
| In-memory v6 image vs old `images2x_up42matched` PNG for `Cartosat2_268895151` (TIFF unchanged) | Max absolute pixel difference 0 in three 512 px windows |
| Visual check of one close/context pair | Cyan target, gray neighbours, no text, banner or ID |
| Evaluator self-test | Pass (old-10 manifest has 14 radar) |
| Four-row A100 smoke | Pass, all rows parsed |

## Results

### Part 1 — GPU drift on the old 10 scenes (completed 7 December 2026, about 20:00 IST)

Same 2,872 input JPEGs as experiment 20, same adapter and decoding. Only the GPU differs.

| GPU | Radar TP/FP/FN | Radar P/R/F1 | Missile TP/FP/FN | Missile P/R/F1 | Radar-or-missile TP/FP/FN | Radar-or-missile P/R/F1 |
|---|---|---|---|---|---|---|
| L40S (experiment 20, saved predictions) | 3/11/11 | .214/.214/.214 | 19/48/11 | .284/.633/.392 | 26/55/18 | .321/.591/.416 |
| A100 (this run) | 2/10/12 | .167/.143/.154 | 19/45/11 | .297/.633/.404 | 25/51/19 | .329/.568/.417 |

97.4 % of answers are identical (2,798/2,872); 74 changed, mostly military-support-vehicle (48) and smallvehicle (13), plus 1 radar and 1 missile. The radar change alone moves radar F1 from .214 to .154, which shows how noisy a 14-radar test is. Later arms are compared with the A100 run only. Source: `reports/OLD10_METRICS.md`.

### Part 2 — v6 17-scene test

Running (started about 20:05 IST).

## Disk cleanup done before this run (researcher-approved)

| Deleted | Files | Size | Reason |
|---|---:|---:|---|
| `experiments/2026-12-02/19_cartosat_explicit_confuser_sft/data/images` | 17,550 | 1.9 GB | ID-leaked crops, superseded by experiment 20 |
| `experiments/2026-12-03/23_cartosat_tight_train/data/images` | 9,255 | 93 MB | Negative-result arm, regenerable by its builder |
| `experiments/2026-12-03/20_cartosat_explicit_confuser_clean/runs/_smoke_v0` | 15 | 354 MB | One-step smoke adapter |

Each experiment folder has a `DELETED_ai.md` line for its deletion. `/sfs` went from 452 MB to 2.4 GB free.
