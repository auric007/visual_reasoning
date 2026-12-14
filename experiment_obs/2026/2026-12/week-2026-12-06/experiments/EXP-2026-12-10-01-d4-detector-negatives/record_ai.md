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

## Why D4 cut false alarms, and why radar fails in every model (11 December 2026, about 03:50 IST)

Offline analysis of saved scores; no new inference. Sources: experiment 27/29 end-to-end scores (10,141 detector boxes, V100 fp16), experiment 28 GT-box scores (5,287 objects, L4 bf16; D4 never scored there), experiment 31 jitter scores (V100 fp16), the D1/D4 training corpora, `cartosat_v7/test/labels_detailed` and `objects_in_poc_train_sites.tsv`. Scripts: scratchpad `why_d4.py`, `radar_deep.py`, `train_radar.py`.

### What reduced D4's false alarms

The change is D4 = D1 + 600 Cartosat detector false alarms labelled background + 300 detector-boxed military-support vehicles (9 Cartosat train scenes). D4 learned to answer "background" on Cartosat detector crops:

| Model | Boxes answered "background" (of 10,141) | Empty boxes (5,912) answered background | True MSV (2,187) answered background | Radar/missile false alarms |
|---|---:|---:|---:|---:|
| V0 | 170 | — | — | 283 |
| D1 | 178 | — | — | 278 |
| D2 | 28 | — | — | 537 |
| D4 | 5,945 | 3,848 | 800 | 152 |

- Of D1's 283 radar/missile false alarms, D4 answers 120 background, 78 missile, 50 radar, 16 military-support vehicle; 128 of D4's 159 are boxes D1 also got wrong.
- Mean p(radar)+p(missile) on empty boxes drops from .048 (D1) to .022 (D4), but on true radars it also drops from .528 to .447.
- The cost lands on real objects: 800 true military-support vehicles, 4 of 17 detected radars and 2 of 25 missiles become "background" end to end. D4 says background even for true radars on clean GT boxes (5/22 exact, 63/220 detector-like jitters); V0, D1 and D2 never answer background for any radar or missile crop.
- Likely reason (visual, 24 random crops of the 600 training false alarms): about 8–10 of 24 show a compact vehicle-sized object (parked rows, vehicle on a road, objects beside buildings), which is probably unlabelled rather than empty. "Background" here means "not annotated", so D4 learned that some compact Cartosat objects are background. Unconfirmed: needs annotation review.

### Why radar does not work (V0 → D4)

**The 22 test radars split into two groups.**

| Group | Radars | Found by any model (GT box, greedy) | p(radar) on GT box |
|---|---:|---|---|
| At a site that also appears in UP42 training scenes (`objects_in_poc_train_sites.tsv`) | 15 | 5 (V0) to 11 (D2) | spread .02–.94 |
| Not at a training site (41906 ×5, 2691465111 line 11, 269146521 line 267) | 7 | 0 in every model | ≤ .04 in every model |

Per radar (GT-box answer and p(radar); V0/D1/D2 L4, D4 V100; end-to-end answers V0 D1 D2 D4; "-" = not detected):

| Scene, line | Type | Long × short (m) | Training site | V0 | D1 | D2 | D4 | End to end |
|---|---|---|---|---|---|---|---|---|
| 2691465111, 11 | RadarSystem | 9.7 × 3.8 | no | MSV .03 | MSV .03 | tank .02 | logistic .01 | MSV MSV tank logistic |
| 2691465111, 16 | RadarSystem | 10.9 × 6.0 | yes | logistic .08 | camo .08 | camo .10 | background .01 | MSV MSV logistic background |
| 2691465141, 16 | RadarSystem | 19.3 × 10.9 | yes | radar .38 | camo .46 | radar .61 | radar .50 | radar camo camo camo |
| 41906, 8 | RadarSystem | 9.8 × 5.2 | no | MSV .00 | MSV .01 | tank .01 | background .00 | - |
| 41906, 9 | RadarSystem | 5.1 × 4.0 | no | MSV .00 | smallvehicle .00 | logistic .01 | background .00 | - |
| 41906, 16 | RadarSystem | 10.9 × 5.6 | no | MSV .00 | MSV .04 | tank .01 | arty .00 | - |
| 41906, 17 | RadarSystem | 8.6 × 4.2 | no | MSV .00 | MSV .00 | tank .01 | MSV .00 | MSV MSV tank background |
| 41906, 18 | FalcoPlus | 7.0 × 3.1 | no | MSV .00 | MSV .00 | MSV .01 | background .00 | MSV MSV tank background |
| 45RYM…702, 206 | RadarSystem | 19.3 × 7.2 | yes | radar .64 | radar .62 | radar .83 | missile .23 | missile missile radar missile |
| 45RYM…702, 207 | RadarSystem | 15.2 × 14.4 | yes | arty .12 | camo .15 | radar .53 | background .31 | radar radar radar radar |
| 268895111, 121 | HT233 | 22.2 × 7.3 | yes | missile .40 | radar .59 | radar .64 | missile .10 | radar radar radar missile |
| 268895111, 129 | Type305A | 10.7 × 4.3 | yes | missile .21 | missile .16 | missile .24 | missile .16 | missile ×4 |
| 268895131, 1184 | HT233 | 15.2 × 3.9 | yes | missile .02 | missile .01 | missile .03 | missile .02 | missile ×4 |
| 268895131, 1187 | Type780 | 14.2 × 4.3 | yes | MSV .21 | radar .23 | radar .53 | radar .43 | MSV logistic radar radar |
| 268895141, 177 | LX15 | 14.3 × 7.1 | yes | missile .25 | radar .43 | radar .51 | missile .18 | MSV ×4 |
| 268895141, 226 | H200 | 11.5 × 7.3 | yes | radar .72 | radar .40 | radar .72 | camo .12 | missile ×4 |
| 268895141, 307 | JY27WideMat | 25.6 × 14.9 | yes | radar .55 | camo .43 | radar .58 | radar .59 | - |
| 269146521, 267 | RadarSystem | 12.9 × 6.4 | no | arty .01 | tank .02 | arty .01 | tank .02 | - |
| 269146521, 317 | RadarSystem | 12.0 × 5.0 | yes | radar .86 | radar .92 | radar .94 | radar .82 | radar ×4 |
| 269146521, 337 | HT233 | 20.5 × 7.5 | yes | radar .83 | radar .92 | radar .88 | radar .84 | missile radar radar missile |
| 269146571, 388 | H200 | 6.2 × 3.1 | yes | missile .12 | missile .27 | smallvehicle .06 | radar .28 | missile missile radar background |
| 269146571, 393 | Type780 | 13.6 × 4.9 | yes | missile .32 | radar .54 | radar .68 | radar .29 | MSV radar radar missile |

**What it is not:**
- not size: the training radars have long side q10/50/90 8.1/13.4/20.3 m, the same range as the test radars (5–26 m, median about 12);
- not missing types: the test types are all in training (RadarSystem 278 objects, HT233 62, H200 48, LX15 38, Type780 23, JY27WideMat 9);
- not class weight: radar fills 1,000 of 11,000 epoch slots.

**What it is:**
- **Resolution and sensor.** Training radars are 979 unique UP42 objects (561 high-resolution 0.3 m rows, 415 low-resolution) and only 3 Cartosat radars. In UP42 crops the antenna array, its shadow, the plinth and circular pads are visible. At Cartosat 0.6 m most radars are a dark rectangle the size of a truck.
  - Truck-mounted types (HT233, H200, LX15, Type305A) go to missile or military-support vehicle.
  - The never-found 41906 radars are small dark blobs next to trees.
- **Even at the same site the UP42 training does not transfer.** 15 test radars sit at sites the model has seen in UP42 imagery (other dates), and still only 5–11 are found on GT boxes.
- **Bimodal ranking on GT boxes.** Non-radar objects scoring above each true radar, D2: 1, 4, 5, 10, 10, 12, 15, 20, 20, 20, 23 | 72, 178, 313, 608, 1,055, 1,208, 1,620, 1,682, 1,790, 2,057, 2,099. About half the radars are recognisable and ranked near the top; the other half look like ordinary vehicles, and no threshold reaches them without thousands of false alarms. V0 and D1 show the same pattern.
- **Detector boxes bury even the good half.** About 90 % of end-to-end radar false alarms are boxes on nothing (V0 98/112, D2 177/208, D4 59/63). Even the best detected radar has 7–20 empty-ground boxes scoring higher, so radar AP falls from about .17–.19 (GT boxes) to about .03.
  - The top D2 radar false alarms are dark structures on rooftops, rooftop equipment, poles and their shadows, and dark objects beside buildings. 14 of the top 40 come from radar-site scene 269146521.
  - These are the same "dark object on a platform or roof" cues the found radars have (317 and 337 sit on rooftops), so the cue that finds radars also produces the false alarms.
- **D4 specifically:** it also pushes some radars to "background", for the reason in the previous section.

**Implications (not started):**
- the radar ceiling on this test is about 15/22 for any VLM trained this way;
- the levers are Cartosat-resolution radar examples (real ones are scarce; simulated D2-style resolution helps a little: GT-box radar 11/22, the best), rooftop and site-structure negatives, and reviewing the 600 D4 background crops for unlabelled objects;
- D5 (running) addresses only the box and neighbour effect from experiment 31, not these.
