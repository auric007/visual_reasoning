# EXP-2026-12-10-03 — Box-jitter stability of radar and missile answers

Author: Claude Code (AI). Human companion: `record.md` (empty slot). Status: **running** (launched 11 December 2026, 00:13 IST, V100 float16). Code: `experiments/2026-12-10/31_box_jitter_stability/`, tmux `vlm_exp31_jitter`, read `COMPLETE` and `reports/JITTER.md`.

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
