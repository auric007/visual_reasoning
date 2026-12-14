# EXP-2026-12-11-02 — Enlarge the detector box before cropping (experiment 33)

Author: Claude Code (AI). Human companion: `record.md` (empty slot). Status: **complete** (launched 11 December 2026, 19:15 IST; stage B done 22:34 IST; V100 float16; inference only). Code: `experiments/2026-12-11/33_box_expansion/`, tmux `vlm_exp33_expand`, log `logs/run.log`.

## Request

The researcher: D2 finds 11 radars on GT boxes but 8 on detector boxes. Their hypothesis is that the detector boxes are not exactly on the object (an IoU mismatch). They asked to expand the detector box a bit, so that it always covers the radar and the GT box is always inside it, and to see whether radar goes back to about 10–11.

## Design

- **Box change:** every detector box is scaled about its own centre by s on both sides, keeping its angle: p' = c + s(p − c).
- **What stays fixed:** matching to ground truth still uses the original detector box (experiment 27, IoU ≥ 0.3), so recall and precision stay comparable. Pixels and crop geometry are identical to experiment 27.
- **Gray neighbours:** for s > 1 the target's own detector box is not drawn as a gray neighbour.
- **Stage A:** the 17 detected radars and 25 detected missiles at s = 1.0, 1.1, 1.2, 1.3 and 1.5, for V0, D1, D2 and D4 (210 crops per model).
  - s = 1.0 is a render check against the experiment 27/29 answers.
  - Box geometry against GT is reported: IoU, the share of the GT box inside, and area ratio.
- **Stage B:** all 10,141 detector boxes scored by D2 at the factor with the most D2 radar+missile hits in stage A (ties go to the smaller factor; chosen on the test, so optimistic). It runs through experiment 27's end-to-end analysis, so the false-alarm cost is counted. Skipped if s = 1.0 wins.
- **Then:** the queue resumes D5 (experiment 32).

## Background from experiment 31 (EXP-2026-12-10-03)

D2's three lost radars:
- l226 and l177 had detector boxes about a third narrower than the object;
- 2691465141 l16 was flipped by the gray detector-box neighbours, which expansion does not change.

Across all 42 detected targets the detector boxes are not smaller on average (median area 1.12× GT).

## Stage A result (11 December 2026, 19:31 IST)

Source: `experiments/2026-12-11/33_box_expansion/reports/EXPAND_TARGETS.md` (copied below).

### Box geometry against the GT box (median over the 42 targets)

| s | IoU with GT | Share of GT inside the box | Box area / GT area | Targets with ≥ 95 % of GT inside |
|---|---:|---:|---:|---:|
| 1.0 | 0.64 | 0.87 | 1.12 | 14/42 |
| 1.1 | 0.64 | 0.96 | 1.35 | 22/42 |
| 1.2 | 0.57 | 0.99 | 1.61 | 27/42 |
| 1.3 | 0.50 | 1.00 | 1.89 | 32/42 |
| 1.5 | 0.38 | 1.00 | 2.52 | 38/42 |

### Hits per model and factor

| Model | Render check (s = 1.0 vs experiment 27/29 answers) | radar s=1.0 | radar s=1.1 | radar s=1.2 | radar s=1.3 | radar s=1.5 | missile s=1.0 | missile s=1.1 | missile s=1.2 | missile s=1.3 | missile s=1.5 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| V0 | 42/42 | 4/17 | 4/17 | 8/17 | 6/17 | 9/17 | 23/25 | 25/25 | 22/25 | 23/25 | 24/25 |
| D1 | 42/42 | 5/17 | 7/17 | 8/17 | 11/17 | 12/17 | 24/25 | 25/25 | 23/25 | 24/25 | 24/25 |
| D2 | 42/42 | 8/17 | 9/17 | 8/17 | 10/17 | 11/17 | 22/25 | 21/25 | 20/25 | 21/25 | 17/25 |
| D4 | 42/42 | 3/17 | 4/17 | 5/17 | 7/17 | 10/17 | 23/25 | 25/25 | 24/25 | 24/25 | 24/25 |

### D2, per radar: answer and p(radar) by factor

| Scene, line | IoU s=1.0 | s=1.0 | s=1.1 | s=1.2 | s=1.3 | s=1.5 |
|---|---:|---|---|---|---|---|
| CARTOSAT2_2691465111, 11 | 0.56 | tank 0.02 | military-support-vehicle 0.07 | camo 0.05 | arty 0.05 | arty 0.17 |
| CARTOSAT2_2691465111, 16 | 0.74 | logistic 0.06 | logistic 0.12 | logistic 0.16 | camo 0.23 | radar 0.44 |
| CARTOSAT2_2691465141, 16 | 0.78 | camo 0.11 | camo 0.10 | camo 0.10 | camo 0.13 | camo 0.12 |
| CARTOSAT_41906, 17 | 0.80 | tank 0.01 | tank 0.01 | tank 0.01 | tank 0.02 | tank 0.03 |
| CARTOSAT_41906, 18 | 0.72 | tank 0.01 | tank 0.01 | military-support-vehicle 0.01 | tank 0.00 | tank 0.01 |
| CARTOSAT_45RYM4607398702, 206 | 0.71 | radar 0.57 | radar 0.84 | radar 0.94 | radar 0.95 | radar 0.98 |
| CARTOSAT_45RYM4607398702, 207 | 0.55 | radar 0.85 | radar 0.93 | radar 0.85 | radar 0.88 | radar 0.80 |
| Cartosat2_268895111, 121 | 0.69 | radar 0.81 | radar 0.90 | radar 0.92 | radar 0.87 | radar 0.91 |
| Cartosat2_268895111, 129 | 0.64 | missile 0.07 | missile 0.09 | missile 0.12 | missile 0.08 | missile 0.19 |
| Cartosat2_268895131, 1184 | 0.49 | missile 0.25 | missile 0.24 | missile 0.27 | missile 0.20 | camo 0.32 |
| Cartosat2_268895131, 1187 | 0.53 | radar 0.58 | radar 0.47 | radar 0.42 | radar 0.51 | radar 0.52 |
| Cartosat2_268895141, 177 | 0.63 | military-support-vehicle 0.05 | military-support-vehicle 0.11 | missile 0.25 | radar 0.64 | radar 0.50 |
| Cartosat2_268895141, 226 | 0.59 | missile 0.30 | radar 0.47 | missile 0.37 | radar 0.40 | radar 0.59 |
| Cartosat2_269146521, 317 | 0.38 | radar 0.63 | radar 0.67 | radar 0.84 | radar 0.91 | radar 0.93 |
| Cartosat2_269146521, 337 | 0.74 | radar 0.76 | radar 0.82 | radar 0.77 | radar 0.93 | radar 0.99 |
| Cartosat2_269146571, 388 | 0.34 | radar 0.82 | radar 0.91 | radar 0.99 | radar 0.95 | radar 1.00 |
| Cartosat2_269146571, 393 | 0.79 | radar 0.60 | radar 0.67 | radar 0.92 | radar 0.91 | radar 0.97 |

Factor with the most D2 radar+missile hits (ties to the smaller factor; chosen on this test, so optimistic): **1.3**.

### Reading

- **Render check:** 42/42 identical answers at s = 1.0 for all four models.
- **Enlarging the box raises radar hits in every model.** At s = 1.3, V0 goes 4 → 6, D1 5 → 11, D2 8 → 10 and D4 3 → 7 (of 17 detected). At s = 1.5 the counts are 9, 12, 11 and 10. This is more than the GT boxes give on the same 17 radars (V0 5, D1 9, D2 10, D4 6), so the effect is not only "the detector box misses part of the radar".
- **Missile** holds for V0, D1 and D4 at every factor. D2 drops at s = 1.5 (22 → 17).
- **D2 per radar:**
  - l177 and l226 (the narrow-box losses) return at s = 1.3.
  - 2691465141 l16 stays camo at every factor (the neighbour effect, as expected).
  - 2691465111 l16 becomes radar only at s = 1.5.
  - For most radars p(radar) rises steadily with the factor.
- **Caveat:** a general "bigger box → more radar" bias would also raise false alarms. Stage B (D2 at s = 1.3 on all 10,141 boxes) measures that. The factor was chosen on this test.

## Stage B result (11 December 2026, 22:34 IST): D2 at s = 1.3 on all 10,141 boxes ("D2x")

Source: `experiments/2026-12-11/33_box_expansion/reports/E2E_EXPAND.md`. Same boxes, same matching, V100 float16.

| Target | Model | Greedy TP/FP/FN | Greedy P/R/F1 | AP | AP − V0 [95% CI] | Best-F1 P/R/F1 |
|---|---|---|---|---:|---|---|
| Radar | D2 | 8/209/14 | .037/.364/.067 | .038 | +.009 [−.031, +.042] | .093/.364/.148 |
| Radar | D2x | 10/692/12 | .014/.455/.028 | .037 | +.008 [−.034, +.046] | .108/.318/.161 |
| Missile | D2 | 22/333/7 | .062/.759/.115 | .430 | +.057 [−.061, +.182] | .667/.483/.560 |
| Missile | D2x | 21/494/8 | .041/.724/.077 | .301 | −.072 [−.208, +.058] | .378/.483/.424 |
| Radar-or-missile | D2 | 35/537/16 | .061/.686/.112 | .228 | −.025 [−.097, +.046] | .284/.608/.388 |
| Radar-or-missile | D2x | 37/1180/14 | .030/.725/.058 | .146 | −.107 [−.196, −.023] | .234/.353/.281 |

Greedy radar-or-missile false positives for D2x: background 808, military-support vehicle 323, logistic 25, small vehicle 18 (D2: 383 / 143 / 5 / 0).

### Reading

- **Enlarging the box finds 2 more radars (8 → 10) but triples radar false alarms (209 → 692).** Radar AP is unchanged (.038 → .037).
- **Radar-or-missile false alarms double (537 → 1,180), and AP drops significantly** (.228 → .146; the only significant difference from V0 in this whole series).
- **So expansion is not a free gain.** Larger boxes push every box towards radar, not just the real radars. This confirms the stage A caveat: the model has a general "loose box / more surroundings → radar" bias. Not recommended for deployment.
