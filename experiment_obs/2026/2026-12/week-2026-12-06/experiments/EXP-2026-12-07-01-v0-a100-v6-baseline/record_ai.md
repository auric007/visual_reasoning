# EXP-2026-12-07-01 — Clean V0 re-baseline on the A100 and the new cartosat_v6 test

Author: AI agent (Claude Code, Opus 5.5). Human companion: [record.md](record.md).

Status: **complete** (launched 7 December 2026, 19:18 IST; finished 22:05 IST). Task ID: RN-20261207-claude-onboarding.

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

### Part 2 — v6 17-scene test (completed 7 December 2026, 22:05 IST)

Fixed clean V0 (experiment 20 adapter), A100, greedy decoding, GT-box classification of all 5,292 scored v6 test objects (17 scenes). All 5,292 answers parsed. Accuracy .656; supported-class macro-F1 .465. This is the **baseline every new arm is compared with**.

| Scope | Radar TP/FP/FN | Radar P/R/F1 | Missile TP/FP/FN | Missile P/R/F1 | Radar-or-missile TP/FP/FN | Radar-or-missile P/R/F1 |
|---|---|---|---|---|---|---|
| All 17 scenes (n=5,292; 22 radar, 51 missile) | 5/20/17 | .200/.227/.213 | 34/66/17 | .340/.667/.450 | 46/79/27 | .368/.630/.465 |
| Old 10 scenes (n=2,868; 14 radar, 30 missile) | 2/10/12 | .167/.143/.154 | 19/34/11 | .358/.633/.458 | 26/39/18 | .400/.591/.477 |
| New 7 scenes (n=2,424; 8 radar, 21 missile) | 3/10/5 | .231/.375/.286 | 15/32/6 | .319/.714/.441 | 20/40/9 | .333/.690/.449 |

Radar-or-missile counts a target predicted as the other target class as correct, so its TP is not radar TP + missile TP.

Other classes (all 17 scenes):

| Class | Support | P | R | F1 |
|---|---:|---:|---:|---:|
| military-support-vehicle | 2,463 | .822 | .507 | .627 |
| smallvehicle | 2,044 | .763 | .909 | .829 |
| camo | 178 | .920 | .517 | .662 |
| logistic | 304 | .230 | .408 | .295 |
| tank | 182 | .376 | .505 | .431 |
| arty | 6 | .000 | .000 | .000 (273 false arty) |
| aerial | 42 | .957 | .524 | .677 |

**The v6 old-10 subset is not exactly the old test.** v6 relabelled about 24 military-support-vehicle rows as camo (concealment = camo) and changed row counts in three scenes (268895131: 811→801, 268895141: 334→336, 268895151: 448→452). Neighbour gray boxes change with the labels. Radar and missile support is the same (14/30). Target false positives fall from 55 to 44, mostly military-support-vehicle (42→30). Compare arms on the v6 numbers above, not with experiment 20.

Per-scene radar/missile table: `experiments/2026-12-07/25_v0_a100_v6_baseline/reports/V6TEST_METRICS.md`. Predictions: `eval/v6test_predictions.jsonl`.

## Disk cleanup done before this run (researcher-approved)

| Deleted | Files | Size | Reason |
|---|---:|---:|---|
| `experiments/2026-12-02/19_cartosat_explicit_confuser_sft/data/images` | 17,550 | 1.9 GB | ID-leaked crops, superseded by experiment 20 |
| `experiments/2026-12-03/23_cartosat_tight_train/data/images` | 9,255 | 93 MB | Negative-result arm, regenerable by its builder |
| `experiments/2026-12-03/20_cartosat_explicit_confuser_clean/runs/_smoke_v0` | 15 | 354 MB | One-step smoke adapter |

Each experiment folder has a `DELETED_ai.md` line for its deletion. `/sfs` went from 452 MB to 2.4 GB free.
