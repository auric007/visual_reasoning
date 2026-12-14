# EXP-2026-12-11-01 — D5: train with detector-style boxes

Author: Claude Code (AI). Human companion: `record.md` (empty slot). Status: **complete** (launched 11 December 2026, 02:49 IST; failed at step about 278 on two 0-byte crops, fixed and resumed from checkpoint 250 at 22:37 IST; training done 03:35 IST and scoring done 06:42 IST on 12 December; V100 float16; final train loss .103). Code: `experiments/2026-12-11/32_detector_style_boxes/`, tmux `vlm_exp32_d5`, log `logs/run.log`; read `COMPLETE`, `reports/E2E_D5.md` and `jitter/reports/JITTER.md`.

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

## Result (12 December 2026, 06:42 IST)

End to end on the 10,141 experiment 27 detector boxes (17 cartosat_v7 test scenes), V100 float16, the same boxes and GPU for all models. Best-F1 thresholds are chosen on this test (optimistic). Sources: `experiments/2026-12-11/32_detector_style_boxes/reports/E2E_D5.md` and `jitter/reports/JITTER.md`.

| Target | Model | Greedy TP/FP/FN | Greedy P/R/F1 | AP | AP − V0 [95% CI] | Best-F1 P/R/F1 |
|---|---|---|---|---:|---|---|
| Radar | V0 | 4/112/18 | .034/.182/.058 | .029 | — | .143/.091/.111 |
| Radar | D2 | 8/209/14 | .037/.364/.067 | .038 | +.009 [−.031, +.042] | .093/.364/.148 |
| Radar | D4 | 3/63/19 | .045/.136/.068 | .031 | +.002 [−.034, +.022] | .076/.227/.114 |
| Radar | **D5** | 2/53/20 | .036/.091/.052 | .036 | +.006 [−.036, +.040] | .082/.318/.131 |
| Missile | V0 | 23/178/6 | .114/.793/.200 | .373 | — | .467/.483/.475 |
| Missile | D4 | 23/96/6 | .193/.793/.311 | .323 | −.050 [−.153, +.037] | .338/.759/.468 |
| Missile | **D5** | 25/101/4 | .198/.862/.323 | .337 | −.036 [−.147, +.060] | .333/.759/.463 |
| Radar-or-missile | V0 | 34/283/17 | .107/.667/.185 | .253 | — | .359/.549/.434 |
| Radar-or-missile | D4 | 33/152/18 | .178/.647/.280 | .264 | +.011 [−.064, +.094] | .375/.412/.393 |
| Radar-or-missile | **D5** | 35/146/16 | .193/.686/.302 | .280 | +.027 [−.047, +.111] | .337/.588/.429 |

Radar-or-missile greedy false positives for D5: background 93, military-support vehicle 46, logistic 1, camo 6, radar↔missile swaps 8 (D4: 100 / 47 / 1 / 4 / 7).

Experiment 31 jitter test with D5:
- render check 47/51 (other models 50–51);
- radar: GT box 3/22, GT box with detector neighbours 5/22, detector-like jitter 4.2 (range 3–6), real crop 2/17 detected;
- missile: GT box 27/29, real crop 25/25 detected.

End to end, D5 answers "background" on 5,130 boxes (D4 5,945). Its 17 detected radars are called missile 8, military-support vehicle 3, background 3, radar 2, camo 1.

### Reading

- **D5 gives the best radar-or-missile numbers of all models:** greedy F1 .302 and AP .280. It finds all 25 detected missiles at about D4's false-alarm level. No AP difference from V0 is significant.
- **Radar did not improve; it got worse:** GT box 7 (D4) → 3, end to end 3 → 2. The detected radars now go mostly to missile. The real detector crop is still below the random-jitter mean (2 vs about 4 on 22 objects).
- **So the detector-style render did not fix radar.** That fits the radar diagnosis (resolution and site cues, not box style). The gain is in missile and in false alarms.
