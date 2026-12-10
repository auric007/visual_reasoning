# EXP-2026-12-10-01 — D4: train on the detector's own Cartosat mistakes

Companion of [record.md](record.md). Author: Claude Code. Task ID: RN-20261207-claude-onboarding.

Status: **complete** (training 11:37–17:41 IST and end-to-end scoring finished 20:31 IST on 10 December 2026, V100 float16; UP42 re-rank row 20:59 IST). Data built about 03:30 IST. Code: `experiments/2026-12-10/29_cartosat_detector_negatives/`. Queue: `experiments/2026-12-10/run_queue_29_30.sh`, tmux `vlm_queue_29_30`, log `queue_29_30.log`.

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

## Result (10 December 2026, 20:31 IST)

End to end on the experiment 27 detector boxes: 10,141 boxes, 17 cartosat_v7 test scenes, V100 float16, same boxes and GPU for all four models. Greedy = token-tree simulation of greedy decoding. Best-F1 thresholds are chosen on this test, so they are optimistic. Source: `experiments/2026-12-10/29_cartosat_detector_negatives/reports/E2E_D4.md`.

| Target | Model | Greedy TP/FP/FN | Greedy P/R/F1 | AP | AP − V0 [95% CI] | Best-F1 P/R/F1 |
|---|---|---|---|---:|---|---|
| Radar | V0 | 4/112/18 | .034/.182/.058 | .029 | — | .143/.091/.111 |
| Radar | D1 | 5/109/17 | .044/.227/.074 | .033 | +.004 [−.019, +.024] | .103/.182/.131 |
| Radar | D2 | 8/209/14 | .037/.364/.067 | .038 | +.009 [−.031, +.042] | .093/.364/.148 |
| Radar | **D4** | 3/63/19 | .045/.136/.068 | .031 | +.002 [−.034, +.022] | .076/.227/.114 |
| Missile | V0 | 23/178/6 | .114/.793/.200 | .373 | — | .467/.483/.475 |
| Missile | D1 | 24/174/5 | .121/.828/.211 | .367 | −.006 [−.106, +.086] | .435/.690/.533 |
| Missile | D2 | 22/333/7 | .062/.759/.115 | .430 | +.057 [−.061, +.182] | .667/.483/.560 |
| Missile | **D4** | 23/96/6 | .193/.793/.311 | .323 | −.050 [−.153, +.037] | .338/.759/.468 |
| Radar-or-missile | V0 | 34/283/17 | .107/.667/.185 | .253 | — | .359/.549/.434 |
| Radar-or-missile | D1 | 34/278/17 | .109/.667/.187 | .256 | +.003 [−.065, +.082] | .368/.490/.420 |
| Radar-or-missile | D2 | 35/537/16 | .061/.686/.112 | .228 | −.025 [−.097, +.046] | .284/.608/.388 |
| Radar-or-missile | **D4** | 33/152/18 | .178/.647/.280 | .264 | +.011 [−.064, +.094] | .375/.412/.393 |

Greedy radar-or-missile false positives by what the box really is:

| Model | Background | Military-support vehicle | Logistic | Camo | Radar↔missile swaps |
|---|---:|---:|---:|---:|---:|
| V0 | 210 | 63 | 3 | 6 | 7 |
| D1 | 189 | 80 | 2 | 7 | 5 |
| D2 | 383 | 143 | 5 | 6 | 5 |
| D4 | 100 | 47 | 1 | 4 | 7 |

Reading:
- D4 does what it was built for. It roughly halves the false alarms at the normal answer (V0 283 → 152, D1 278 → 152): background 210 → 100, military-support vehicles 63 → 47. Missile recall stays the same (23/29), so missile greedy F1 rises from .20 to .31 and radar-or-missile greedy F1 from .185 to .280, the best of the four models.
- Radar does not improve: 3/22 found at the normal answer (V0 4, D2 8). Radar AP stays at about .03.
- Ranking quality (AP) is unchanged: every CI includes zero, and missile AP is slightly lower (.323). D4 mainly moves the operating point: it says "radar" or "missile" less often, with fewer false alarms at the same recall.
- UP42 re-ranking with D4 (experiment 30): radar α = 0 again (no change); missile +.006 AP.
