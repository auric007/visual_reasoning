# Week plan (AI) — 6 to 12 December 2026

Author: AI agent (Claude Code, Opus 5.5). Human companion: [plan.md](Projects/vlm/experiment_obs/2026/2026-12/week-2026-12-06/plan.md).

Status: **proposal only.** Nothing below is authorized until the researcher approves it. Decision context: [D-20261207-01](../../../knowledge/decisions_ai.md).

## Goal

Build a better Cartosat radar and missile classifier using UP42 data plus the 9 Cartosat training scenes in `cartosat_v6/train` (3 radar, 11 missile, 2,128 scored objects). No more Cartosat imagery is available, so the VLM training itself has to close the UP42-to-Cartosat domain gap.

Evaluation for every arm: the v6 17-scene test (5,292 GT boxes, 22 radar, 51 missile), on the A100, against the experiment 25 V0 baseline. Report all scenes, the old-10 subset and the new-7 subset. Primary metric: radar F1, then radar-or-missile F1.

## What the clean V0 training set looks like today

| Source | Rows | Radar | Missile |
|---|---:|---:|---:|
| lowres_poc LR | 3,124 | 905 (radar and missile counted over LR and HR together) | 918 (LR and HR together) |
| lowres_poc HR | 3,070 | | |
| UP42 unique LR | 618 | 94 | 77 |
| Cartosat train (old 5 scenes) | 1,061 | 1 | 5 |
| Detector false-positive backgrounds | 400 | 0 | 0 |

Almost all target supervision comes from UP42 imagery, and over a third of rows come from high-resolution scenes that look nothing like Cartosat.

## Proposed sequence

- [ ] **Step 0 — measure the gap (CPU only, about 1 hour).** Compare Cartosat training-scene crops with UP42 LR and HR crops on sharpness (edge spread and high-frequency power), noise in flat areas, colour and luminance, and object size in pixels for radar and missile. No labels from the test scenes are used. The result sets the degradation settings for D2 and tells us whether HR rows are hurting.
- [ ] **D1 — more real Cartosat (control arm).** V0 recipe plus all 9 v6 Cartosat training scenes, with Cartosat targets repeated with flips and 90-degree rotations. This measures what the extra real Cartosat data alone is worth.
- [ ] **D2 — Cartosat-simulated UP42 (main bet).** D1 plus degraded copies of UP42 targets and confusers. The degradation is fitted label-free on the 9 Cartosat training scenes: radiometric match, then blur to Cartosat sharpness, then noise transfer, with randomized strength per crop (the order and method come from `/sfs/degradation_pipeline`). The degradation is applied to the scene before cropping, so the close and context views stay consistent.
- [ ] **D3 — resolution control (optional).** Best of D1/D2 with HR UP42 rows removed or downsampled to Cartosat ground resolution.

Each arm keeps everything else fixed: Qwen3-VL-8B base, language and merger LoRA r8/alpha 16, frozen vision, 11 labels, answer plus EOS loss, one epoch. Each arm takes about 2 hours of training and 1.3 hours of v6 evaluation on the A100.

## Constraints

- `/sfs` has only about 1.5 GB free after experiment 25. New arms reference experiment 20 images instead of copying them. More space is needed before D2.
- No text, IDs or labels drawn into pixels; the experiment 20 leakage audit runs on every new image set.
