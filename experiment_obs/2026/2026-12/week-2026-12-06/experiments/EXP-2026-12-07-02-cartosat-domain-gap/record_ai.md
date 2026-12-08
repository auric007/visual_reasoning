# EXP-2026-12-07-02 — Closing the UP42-to-Cartosat domain gap (arms D1, D2, D3)

Author: AI agent (Claude Code, Opus 5.5). Human companion: [record.md](record.md).

Status: **complete** (queued 7 December 2026, about 20:20 IST; finished 8 December 2026, 14:57 IST). Task ID: RN-20261207-claude-onboarding.

## Request and design

The researcher asked Claude to run D2 (UP42 examples degraded to look like Cartosat) and D3 (high-resolution UP42 removed), and to find out whether any of these techniques improves Cartosat numbers. D1 is the control that separates "more real Cartosat data" from "simulated Cartosat look". Decision context: [D-20261207-01](../../../../../knowledge/decisions_ai.md).

**Hypothesis.** In V0's training data almost every radar and missile is a UP42 image, while almost every Cartosat row is a confuser, so the model can learn "Cartosat look means not a target". Training on UP42 targets that look like Cartosat should break that shortcut and raise Cartosat radar and missile recall without adding false positives.

**Baseline and success criterion.** Fixed clean V0 on the A100 ([EXP-2026-12-07-01](../EXP-2026-12-07-01-v0-a100-v6-baseline/record_ai.md)), same 5,292 v6 test GT boxes. Primary: radar F1. Secondary: radar-or-missile F1. Reported for all 17 scenes, the old 10 and the 7 new scenes.

| Arm | Change |
|---|---|
| Common to all | V0 recipe unchanged: fresh Qwen3-VL-8B base, language+merger LoRA r8/alpha 16, frozen vision, 11 labels, answer+EOS loss, one epoch of 11,000 balanced rows (1,375 steps), seed 20261202, same 400 background rows. Cartosat = all 9 v6 train scenes (old 5-scene rows dropped). Confuser classes take at most 50 % of their 1,000-row target from Cartosat; the 3 Cartosat radars and 11 missiles are each used in all 8 flip/rotation variants. |
| D1 | UP42 rows clean, as in V0 |
| D2 | D1 selection; each UP42 row replaced by its Cartosat-simulated version with probability 0.7 (hash of the row ID, independent of class), random strength per row |
| D3 | D2, with the UP42 pool restricted to low-resolution scenes |

**Cartosat simulation** (fitted label-free on the 9 Cartosat train scenes only): per-channel colour LUT, then rescale to 0.30 m/px, then 0.60 m effective resolution (area-downsample and bilinear-upsample, like the Cartosat test path), then a fitted Gaussian blur, then noise with Cartosat's residual power spectrum. Building blocks come from `/sfs/prev_exp/degradation_pipeline/fft/fourier_degrade.py`; order is match, then blur, then noise.

## Setup

| Item | Value |
|---|---|
| Run directory | `/sfs/vlm_qwen/experiments/2026-12-07/26_cartosat_domain_gap/` |
| Code | Unversioned. `scripts/common.py`, `measure_gap.py`, `build_arms.py`, `train_arm.py` (experiment 19 trainer), `eval_arm.py` (experiment 25 evaluator), `compare.py`, `run_all.sh` |
| tmux | `vlm_exp26_gap` (step 0), then `vlm_exp26_queue` |
| Order | Step 0 → build → wait for experiment 25 → D2, D1, D3 (each: token audit, preflight, train, dev, v6 test) → `reports/COMPARISON.md` |
| Disk | Arms reference experiment 20 crops when the same object is reused; optimizer checkpoints are deleted after each arm; the queue stops if `/sfs` has under 2 GB free |
| Scene cache | Cartosat UP42-matched scene arrays cached on the ephemeral container disk (scratch); regenerable |

## Results

All arms: 1,375 steps from the untouched base, then dev (982 clean UP42 rows) and the v6 17-scene GT-box test, A100, greedy. Training speed on the shared A100: D2 14.8 s/step, D1 6.9, D3 5.3. Source: `experiments/2026-12-07/26_cartosat_domain_gap/reports/COMPARISON.md`.

### v6 test, all 17 scenes (5,292 objects: 22 radar, 51 missile)

| Model | Radar TP/FP/FN | Radar P/R/F1 | Missile TP/FP/FN | Missile P/R/F1 | Radar-or-missile TP/FP/FN | Radar-or-missile P/R/F1 |
|---|---|---|---|---|---|---|
| V0 (experiment 25) | 5/20/17 | .200/.227/.213 | 34/66/17 | .340/.667/.450 | 46/79/27 | .368/.630/.465 |
| D1 V0 data + 9 Cartosat scenes | 8/23/14 | .258/.364/.302 | 33/84/18 | .282/.647/.393 | 45/103/28 | .304/.616/.407 |
| D2 D1 + Cartosat-simulated UP42 | 11/44/11 | .200/.500/.286 | 36/159/15 | .185/.706/.293 | 54/196/19 | .216/.740/.334 |
| D3 D2 with low-res UP42 only | 9/47/13 | .161/.409/.231 | 34/113/17 | .231/.667/.343 | 50/153/23 | .246/.685/.362 |

Radar objects changed versus V0: D1 4 fixed / 1 broken; D2 6 / 0; D3 4 / 0.

### Subsets (radar-or-missile P/R/F1)

| Model | Old 10 (14 radar, 30 missile) | New 7 (8 radar, 21 missile) |
|---|---|---|
| V0 | .400/.591/.477 | .333/.690/.449 |
| D1 | .321/.568/.410 | .286/.690/.404 |
| D2 | .260/.773/.389 | .168/.690/.270 |
| D3 | .333/.659/.443 | .181/.724/.290 |

### Re-scored with cartosat_v7 test labels (estimate; v6 crops reused, 5 removed camo nets dropped; 22 radar, 29 missile)

| Model | Radar P/R/F1 | Missile P/R/F1 | Radar-or-missile TP/FP/FN | Radar-or-missile P/R/F1 |
|---|---|---|---|---|
| V0 | .208/.227/.217 | .263/.897/.406 | 37/86/14 | .301/.725/.425 |
| D1 | .267/.364/.308 | .224/.897/.359 | 38/108/13 | .260/.745/.386 |
| D2 | .200/.500/.286 | .124/.828/.216 | 40/208/11 | .161/.784/.268 |
| D3 | .164/.409/.234 | .178/.897/.297 | 39/162/12 | .194/.765/.310 |

### Dev (982 clean UP42 rows, sanity check only)

| Model | Accuracy | Radar F1 | Missile F1 |
|---|---:|---:|---:|
| D1 | .513 | .673 | .629 |
| D2 | .506 | .684 | .620 |
| D3 | .418 | .577 | .571 |

### Reading

- Real Cartosat targets (D1) give the best radar F1 (.302 vs .213) at a moderate precision cost.
- The Cartosat simulation (D2) gives the highest radar recall (11/22, none of V0's lost) and target recall (.740), but target false positives rise from 79 to 196. This supports the "Cartosat look means not a target" shortcut hypothesis (removing the cue raises acceptance), but the model now over-accepts.
- Dropping high-res UP42 (D3) does not help: fewer radar rows (635 unique), lower dev, lower radar than D2.
- No arm beats V0 on radar-or-missile F1. With 22 radar objects, one object moves radar recall by 4.5 points.
- All arms trained on v6 Cartosat labels; radar/missile training labels are identical in v7.
- Predictions store only the greedy answer, no class probabilities, so a confidence-threshold trade-off needs a separate likelihood-scoring run.
