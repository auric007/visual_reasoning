# EXP-2026-12-10-03 — Box-jitter stability of radar and missile answers

Author: Claude Code (AI). Human companion: `record.md` (empty slot). Status: **complete** (launched 11 December 2026, 00:13 IST; all four models finished 01:35 IST; V100 float16). Code: `experiments/2026-12-10/31_box_jitter_stability/`, tmux `vlm_exp31_jitter`, read `COMPLETE` and `reports/JITTER.md`.

## Request

The researcher asked to run repeated seeds to confirm that the radar answers lost between GT boxes and detector boxes (D2: 11 → 8) are not random.

## Design

Scoring is deterministic (exact class likelihoods, no sampling), so re-running the same crop gives the same answer. The seed therefore randomises the box. For all 22 radars and 29 missiles of the cartosat_v7 test (outside Delete):

| Condition | What changes |
|---|---|
| `orig` | Experiment 28's own GT crop files, scored on the V100: GPU and dtype check against the L4 bf16 run |
| `exact` | GT box re-rendered (target removed from the gray neighbours) |
| `mild_s1`–`s10` | GT box jittered: shift ±10 % of the box sides, each side × 1/1.2–1.2, angle ±6°; median IoU with GT .77 |
| `det_s1`–`s10` | Detector-like jitter: shift ±20 %, sides × 1/1.35–1.35, angle ±10°; median IoU .62 (real detector boxes on these objects: .645) |
| `gtbox_detnb` | GT box, detector boxes as gray neighbours: neighbour effect alone |
| `detbox_gtnb` | Matched detector box, GT neighbours: box effect alone (42 detected objects) |

1,215 crops per model; models D2, D1, V0, D4 in that order (about 20 min each).

## D2 result (11 December 2026, 00:35 IST)

Source: `experiments/2026-12-10/31_box_jitter_stability/reports/JITTER.md` (all four models when complete).

Checks: experiment 28's crop files give the same D2 answer on the V100 (fp16) as on the L4 (bf16) for 51/51 objects, and the re-rendered GT crop matches them for 51/51. The GPU and dtype play no part in the 11 → 8 radar change.

| D2 radar (22) | Found |
|---|---:|
| GT box | 11 |
| GT box, detector boxes as neighbours | 9 |
| Mild jitter (median IoU .77), 10 seeds: mean (sd) [min–max] | 9.5 (1.6) [6–11] |
| Detector-like jitter (median IoU .62), 10 seeds | 11.1 (0.9) [10–13] |
| Detected radars only (17): GT box / detector box with GT neighbours / real end-to-end crop | 10 / 9 / 8 |

| D2 missile (29) | Found |
|---|---:|
| GT box | 24 |
| Mild jitter, 10 seeds | 23.0 (1.1) [21–24] |
| Detector-like jitter, 10 seeds | 21.7 (2.2) [18–25] |
| Detected missiles only (25): GT box / detector box / end to end | 22 / 22 / 22 |

The three radars lost on real detector boxes, under random jitter:

| Radar | Detector-like jitter: still radar | GT box + detector neighbours | Detector box + GT neighbours | Detector box vs GT: short side, area |
|---|---:|---|---|---|
| 268895141, 226 | 10/10 | radar | missile | .66×, .64× |
| 268895141, 177 | 8/10 | radar | military-support-vehicle | .70×, .63× |
| 2691465141, 16 | 9/10 | camo | camo | 1.13×, 1.24× |

Reading:
- Random box changes of detector size do not lower D2's radar count on average (11.1 versus 11), so the loss of 3 radars is not what a random box change does.
- The losses are specific and reproducible. For lines 226 and 177 the detector box is about a third narrower than the object, and that box alone flips the answer. For line 16 the gray detector boxes around it flip the answer even with the GT box.
- Stability follows confidence: radars with GT-box p ≥ .8 keep the answer in 9.7/10 detector-like jitters, borderline ones (right, p < .8) in 8.8/10. For missile: 9.7 versus 7.2/10; 4 of 9 borderline missiles flip in at least 3 of 10 jitters.
- This corrects my earlier reply, which said small box changes flip borderline radars in general. Most borderline radars survive random jitter; the real detector boxes fail in particular ways (narrower boxes, surrounding detector boxes). Two narrow boxes are too few to call this a detector bias: over all 42 detected targets, detector boxes are not smaller (median area 1.12× GT).

## All four models (11 December 2026, 01:35 IST)

Source: `experiments/2026-12-10/31_box_jitter_stability/reports/JITTER.md` and `JITTER.json`. 22 radars and 29 missiles of the cartosat_v7 test outside Delete; greedy answer from the experiment 28 token-tree simulation; all scores V100 float16.

**Checks.** GPU (same experiment 28 crop files, L4 bf16 against V100 fp16): V0 50/51, D1 49/51, D2 51/51 identical answers (D4 was never scored on the L4). Render (`exact` against `orig`): 50/51 for V0, D1 and D4, 51/51 for D2.

### Radar, all 22 objects

| Model | GT box | GT box, detector neighbours | Mild jitter, mean [min–max] | Detector-like jitter, mean [min–max] |
|---|---:|---:|---|---|
| V0 | 5 | 5 | 6.2 [3–7] | 6.1 [3–8] |
| D1 | 9 | 5 | 6.6 [5–8] | 7.6 [5–10] |
| D2 | 11 | 9 | 9.5 [6–11] | 11.1 [10–13] |
| D4 | 7 | 6 | 6.6 [5–8] | 6.2 [3–8] |

### Radar, the 17 objects the detector found (the fair comparison with the real detector boxes)

| Model | GT box | GT box, detector neighbours | Detector-like jitter, 10 seeds: mean [min–max] | Detector box, GT neighbours | Real end-to-end crop | Real crop against random seeds |
|---|---:|---:|---|---:|---:|---|
| V0 | 5 | 5 | 5.5 [3–7] | 4 | 4 | inside the range (1 seed lower) |
| D1 | 9 | 5 | 7.1 [5–9] | 6 | 5 | at the minimum |
| D2 | 10 | 9 | 10.2 [9–12] | 9 | 8 | below all 10 seeds |
| D4 | 6 | 5 | 5.3 [2–7] | 4 | 3 | 1 seed lower |

Per-seed detector-like counts on the 17: V0 5,5,5,6,6,7,7,3,5,6; D1 6,8,8,6,6,7,9,5,8,8; D2 9,12,10,10,11,11,10,10,9,10; D4 5,5,7,7,2,6,4,4,6,7.

### Missile, the 25 objects the detector found

| Model | GT box | GT box, detector neighbours | Detector-like jitter, mean [min–max] | Detector box, GT neighbours | Real end-to-end crop |
|---|---:|---:|---|---:|---:|
| V0 | 25 | 24 | 23.5 [22–25] | 23 | 23 |
| D1 | 24 | 25 | 23.4 [21–25] | 24 | 24 |
| D2 | 22 | 22 | 19.9 [17–23] | 22 | 22 |
| D4 | 24 | 25 | 21.9 [21–24] | 24 | 23 |

All 29 missiles: GT box V0/D1/D2/D4 27/26/24/26; detector-like jitter mean 24.5/25.2/21.7/23.6.

### Reading

- **Radar: the real detector boxes are worse than random boxes of the same IoU in every model**, by 1.5 (V0), 2.1 (D1), 2.2 (D2) and 2.3 (D4) radars out of 17 against the random mean. Only for D2 is it clear of chance (below all 10 seeds); V0 and D4 have too few radar hits to separate it from seed noise, D1 sits at the minimum.
- **Two separate causes.** (1) The specific detector box: detector box with GT neighbours already loses 1–2 radars against the GT box in every model. (2) The gray detector-box neighbours: GT box with detector neighbours loses 4 of D1's 9 radars (lines 206 and 121 → missile, 2691465141 line 16 → camo, 1187 → military-support-vehicle), 1 of D2's 10, 1 of D4's 6, 0 of V0's 5 (V0 swaps one).
- **Missile: no detector-specific loss.** The real crops do as well as the GT box and better than the random mean in D1, D2 and D4.
- **Stability follows GT-box confidence for missile in every model** (confident: 9.6–9.9 hits out of 10 under detector-like jitter, never 3+ flips). For radar only 2–3 objects per model are confident, too few to summarise.
- **Correction (repeat):** the earlier chat explanation that small box changes flip borderline radars in general was too strong. Random jitter of detector-like IoU costs little radar on average (D2 none, V0 none, D4 about 1, D1 about 2 out of 9 on the 17 detected); the larger losses come from the specific detector boxes and their neighbour overlays.
- **Possible next steps (not started, not authorised):** train with detector-style positives (matched detector boxes and detector neighbour overlays from the 9 Cartosat train scenes and UP42), or with random box jitter as augmentation; then rerun this test.
