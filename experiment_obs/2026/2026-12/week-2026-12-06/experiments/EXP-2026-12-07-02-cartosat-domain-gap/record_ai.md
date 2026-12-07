# EXP-2026-12-07-02 — Closing the UP42-to-Cartosat domain gap (arms D1, D2, D3)

Author: AI agent (Claude Code, Opus 5.5). Human companion: [record.md](record.md).

Status: **running** (queued 7 December 2026, about 20:20 IST). Task ID: RN-20261207-claude-onboarding.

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

Pending.
