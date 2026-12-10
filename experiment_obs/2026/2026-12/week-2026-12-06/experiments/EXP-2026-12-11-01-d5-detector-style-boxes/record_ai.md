# EXP-2026-12-11-01 — D5: train with detector-style boxes

Author: Claude Code (AI). Human companion: `record.md` (empty slot). Status: **running** (launched 11 December 2026, 02:49 IST; V100 float16). Code: `experiments/2026-12-11/32_detector_style_boxes/`, tmux `vlm_exp32_d5`, log `logs/run.log`; read `COMPLETE`, `reports/E2E_D5.md` and `jitter/reports/JITTER.md`.

## Request

After experiment 31 (EXP-2026-12-10-03), the researcher asked to start the proposed next step: train with detector-style examples (detector boxes, detector neighbour overlays, shifted boxes).

## Why

Experiment 31 found that on the 17 detected radars the real detector crops lose 1.5–2.3 radars against random boxes of the same IoU in every model. There are two causes: the specific detector box, and the gray detector-box neighbours (these alone remove 4 of D1's 9 GT-box radars). No radar or missile training crop has ever shown either: every positive had its exact GT box and GT neighbours. D4's only detector-style crops were background and military-support-vehicle, so in D4 that render style was tied to those two classes (a possible shortcut).

## Design (one change from D4)

- **Base:** the D4 corpus and 11,000-row epoch unchanged (same objects, same slot order), same trainer (fresh Qwen3-VL-8B base, text+merger LoRA r8/α16, frozen vision, answer+EOS loss, LR 1e-4, batch 1 × 8, one epoch = 1,375 steps, float16 on the V100).
- **Change:** each annotated D4 row (lowres_poc, up42_unique, cartosat_v6_train; all 10 non-background classes) is re-rendered detector style with probability 0.5, chosen by a hash of the row ID only, independent of class: 3,872 of the unique rows. The 400 experiment 20 background rows and 900 experiment 29 Cartosat detector rows are unchanged.
- **UP42 / lowres_poc detector-style render** (no detector run exists on those scenes):
  - target = GT box jittered at experiment 31's "det" level (QA sample: IoU with GT q10/50/90 .54/.62/.74);
  - neighbours = other GT objects, each kept with p = .78 and jittered the same way;
  - plus Poisson(1.5 + 0.25 × other GT objects in the window) object-sized boxes at random positions.
- **Calibration** (Stage-1.5 detector, 9 Cartosat train scenes):
  - recall at IoU 0.3 is .78, and matched IoU q10/50/90 is .49/.69/.83;
  - within ±520 px of each object there are .267 (train) / .264 (test) unmatched detector boxes per other GT object, and about 2 when the window is empty;
  - 97 % of unmatched boxes lie on nothing.
  - The first draft used the scene-wide rate of 1.22 per object, which gave about 39 extra boxes per crop; it was replaced by the local rate before the build (QA mean now 8.7).
- **Cartosat train detector-style render** (same pixels as D1):
  - target = the real detector box matched one-to-one at IoU ≥ 0.3, otherwise the jittered GT box;
  - neighbours = all real detector boxes;
  - the D1 flip/rotation variant is applied afterwards.
- **Checks:**
  - no text in pixels (asserted);
  - the restyled share is between .35 and .65 for every non-background class (asserted, reported in `reports/BUILD_QA.json`);
  - the balanced epoch has the same answers in the same order as D4;
  - all images exist.
  - Visual QA of 8 UP42 and 4 Cartosat crops: correct cyan target, gray neighbours, no text, Cartosat crops pixel-aligned with their D1 originals.
- **Evaluation** (all V100 float16, comparable to V0/D1/D2/D4):
  1. the experiment 31 box-jitter test (1,215 crops; GT box, 20 jitters, real detector box);
  2. end to end on the 10,141 experiment 27 detector boxes with the experiment 27 analysis (`reports/E2E_D5.md`);
  3. jitter analysis with D5 added (`jitter/reports/JITTER.md`).
- **What would count as success:**
  - more of the 17 detected radars survive on the real detector crops (D4 3, D1 5, D2 8);
  - the real-crop count is no longer below the random-jitter range;
  - missile and the false-alarm reduction of D4 are kept.
- **Expected timing:** build about 1 h, training about 6 h, scoring about 3.2 h; complete around 13:00 IST on 11 December.
