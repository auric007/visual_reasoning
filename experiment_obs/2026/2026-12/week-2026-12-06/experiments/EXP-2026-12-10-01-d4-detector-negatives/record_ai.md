# EXP-2026-12-10-01 — D4: train on the detector's own Cartosat mistakes

Companion of [record.md](record.md). Author: Claude Code. Task ID: RN-20261207-claude-onboarding.

Status: **queued** (data built 10 December 2026, about 03:30 IST; the GPU job waits for the stage2 YOLO training to exit). Code: `experiments/2026-12-10/29_cartosat_detector_negatives/`. Queue: `experiments/2026-12-10/run_queue_29_30.sh`, tmux `vlm_queue_29_30`, log `queue_29_30.log`.

## Request

The researcher asked to start D4 and the re-ranking study, and to use UP42 data wherever quantity matters; the 9 Cartosat train scenes are for fine-tuning.

## Why

In experiment 27 (end to end on the SHIP_LOWRES_PILOT detector boxes), about three quarters of every model's greedy radar/missile false positives were detector boxes on nothing labelled (V0 210 of 283), and military-support vehicles were most of the rest. No model has trained on this detector's Cartosat false alarms: D1's background rows are 400 UP42 boxes from an older detector.

## Data

D4 = D1 (experiment 26: V0 data + 9 Cartosat train scenes, 8,273 unique rows) + 900 new rows from the 9 cartosat_v7 **train** scenes and the same detector (boxes x2 into label space, boxes centred in Delete dropped):

- **600 background:** detector boxes touching no annotated object (IoU < 0.1 with every GT object including Delete-area ones, centre not inside any GT polygon). Pool 2,557; chosen scene-diverse (about 110 per scene; 25 from 268329211).
- **300 military-support-vehicle:** detector boxes matched one-to-one (IoU ≥ 0.3) to a GT military-support vehicle. Pool 1,131.
- Crops rendered exactly like the experiment 27 test crops (experiment 28 pixels, detector box as cyan target, other detector boxes as gray neighbours, no text).

Epoch: same length as D1, 11 classes x 1,000 rows = 11,000 rows, 1,375 optimizer steps. Background = 400 UP42 + 600 Cartosat (no repetition, D1 repeated its 400 UP42 rows 2.5 times); military-support-vehicle = a seeded 1,000 of its 1,300 unique rows; every other class as D1. 832 of the 11,000 epoch rows are new Cartosat detector-box rows. Plan: `reports/DATA_PLAN.json`. CPU preflight passed (11,000 rows, all 11 classes, exact answer+EOS supervision).

Caveat: "background" means no annotation. A visual check of one row showed a small dark object in an open field; some background rows may be real unlabelled objects.

## Training

Unchanged V0 recipe (fresh Qwen3-VL-8B base, text+merger LoRA r8/alpha16, frozen vision, answer+EOS loss, LR 1e-4 cosine, batch 1 x accum 8, one epoch). **Precision change:** the current GPU is a V100 (no native bfloat16), so `scripts/train_d4.py` runs the experiment 19 trainer with the base in float16, fp16 autocast with loss scaling, and LoRA weights in float32. A 5-step smoke run comes first; the queue stops if the loss is NaN. Float16 training is untested in this project; expected 8–10 h.

## Evaluation (planned)

- End to end on the experiment 27 detector boxes (10,141, 17 v7 test scenes), float16 on the same V100 as V0/D1/D2 there: `scripts/compare_e2e.py` → `reports/E2E_D4.md` (D4 vs V0, D1, D2).
- D4 on the 42 clean UP42 scenes (experiment 30) as a source-domain check and for re-ranking.
- No dev-set greedy evaluation: greedy generation in bfloat16 is impractical on the V100.

Results: pending.
