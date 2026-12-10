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
