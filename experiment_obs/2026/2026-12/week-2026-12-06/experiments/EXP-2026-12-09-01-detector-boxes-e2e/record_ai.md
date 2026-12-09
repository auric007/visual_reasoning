# EXP-2026-12-09-01 — detector boxes → VLM, end to end on the cartosat_v7 test

Companion of [record.md](record.md). Author: Claude Code. Task ID: RN-20261207-claude-onboarding.

Status: **running** (scoring launched 9 December 2026, 14:46 IST, NVIDIA V100 32 GB). Code: `experiments/2026-12-08/27_cartosat_detector_boxes/` (folder created 8 December, hence the path date).

## Request

The researcher dropped the detector package into `27_cartosat_detector_boxes/inputs/predictions/` and replied "done" to "I won't start until you've dropped the files and said go". Plan: (1) score the detector alone, (2) run V0, D1 and D2 on every predicted box with the same crops as before, (3) score end to end against `cartosat_v7/test`.

## Inputs

- Package: `cartosat_ship_lowres_pilot_all32_20261204.zip` (34.7 GB). SHIP_LOWRES_PILOT detector: full982 Stage-1 + carto_hv Stage-1.5, class-agnostic `object`, RGB+NIR. Stage-1.5 single-view full-scene run, gate 0.38, decode floor 0.05, NMS IoU 0.15; lowest score in the files 0.381; no Delete filter.
- Only small files were unpacked (`inputs/extracted/`, about 20 MB): `/sfs` has about 27 GB free, so the 50 GB of heatmaps and 27 GB of TIFFs stay zipped.
- The 17 test TIFFs inside are byte-identical (sha256) to `cartosat_v7/test/images`.
- **Coordinate space:** the detector boxes are native TIFF pixels, but `cartosat_v7/test/labels_simple` and `labels_delete` are in the 2x `images2x` space (largest label x 40,664 on a 20,817-wide TIFF). Boxes are multiplied by 2. `inputs/README_ai.md` said the labels were native; corrected.

## Step 1 — detector alone (complete)

Script `scripts/detector_stats.py`. Boxes centred strictly inside a Delete polygon are dropped (the same rule that removes GT objects from scoring). GT = 5,287 scored v7 objects. Class-agnostic greedy one-to-one matching by descending score, rotated-polygon IoU. Source: `reports/DETECTOR_ONLY.md`.

Boxes: 60,097 in total; 49,956 centred in Delete (83 %); **10,141 kept**. Of the kept boxes, 4,229 (41.7 %) match a GT object at IoU ≥ 0.3 and 3,724 (36.7 %) at IoU ≥ 0.5.

| Class | GT | Found IoU ≥ 0.3 | Recall | Found IoU ≥ 0.5 | Recall |
|---|---:|---:|---:|---:|---:|
| radar | 22 | 17 | .773 | 14 | .636 |
| missile | 29 | 25 | .862 | 23 | .793 |
| aerial | 42 | 40 | .952 | 35 | .833 |
| arty | 6 | 6 | 1.000 | 4 | .667 |
| camo | 174 | 108 | .621 | 92 | .529 |
| logistic | 304 | 161 | .530 | 149 | .490 |
| military-support-vehicle | 2,583 | 2,187 | .847 | 1,974 | .764 |
| smallvehicle | 2,044 | 1,628 | .796 | 1,380 | .675 |
| tank | 83 | 57 | .687 | 53 | .639 |
| **all** | 5,287 | 4,229 | .800 | 3,724 | .704 |

Radar-or-missile: the detector reaches 42/51 (.824) at IoU ≥ 0.3. That is the ceiling for every VLM. The 5 radar and 4 missile it misses count as false negatives below.

| Scene | Boxes | In Delete | Kept | GT | GT found (0.3) | Radar found/GT | Missile found/GT |
|---|---:|---:|---:|---:|---:|---|---|
| 261807111 | 525 | 0 | 525 | 371 | 278 | 0/0 | 0/0 |
| 268895111 | 1409 | 892 | 517 | 116 | 82 | 2/2 | 3/3 |
| 268895131 | 14899 | 13462 | 1437 | 797 | 643 | 2/2 | 3/4 |
| 268895141 | 2770 | 2233 | 537 | 336 | 221 | 2/3 | 5/5 |
| 268895151 | 601 | 0 | 601 | 452 | 398 | 0/0 | 0/0 |
| 2691465111 | 185 | 18 | 167 | 64 | 56 | 2/2 | 0/0 |
| 2691465141 | 377 | 177 | 200 | 92 | 63 | 1/1 | 0/0 |
| 2691465201 | 6735 | 5232 | 1503 | 986 | 843 | 0/0 | 0/0 |
| 269146521 | 8442 | 6999 | 1443 | 424 | 382 | 2/3 | 9/9 |
| 269146541 | 3044 | 2430 | 614 | 91 | 69 | 0/0 | 0/0 |
| 269146571 | 4299 | 3480 | 819 | 395 | 327 | 2/2 | 5/6 |
| 269146581 | 225 | 0 | 225 | 171 | 125 | 0/0 | 0/0 |
| 25493 | 206 | 78 | 128 | 50 | 43 | 0/0 | 0/0 |
| 41906 | 3951 | 3885 | 66 | 22 | 12 | 2/5 | 0/2 |
| 45RYM | 2866 | 2497 | 369 | 233 | 147 | 2/2 | 0/0 |
| 46RCT | 6725 | 6052 | 673 | 501 | 420 | 0/0 | 0/0 |
| 50QJL | 2838 | 2521 | 317 | 186 | 120 | 0/0 | 0/0 |

Caveat: dropping Delete-centred boxes is an evaluation rule, not something a deployed pipeline could do. Without it the VLM would face 60,097 boxes, mostly in Delete areas.

## Step 2 — crops (complete)

Script `scripts/build_det_crops.py`: experiment 28's exact pixel recipe and crop geometry (UP42-matched RGB, bilinear 2x, close pad 150 + context pad 500, cyan target, no text). Gray neighbours are the other **detector** boxes of the scene (all 60,097, including Delete-centred ones), as a deployed pipeline would draw them; no ground truth enters the pixels. 10,141 pairs, 1.7 GB in `data/det_images/`, manifest `data/det_manifest.jsonl`. Box labels at IoU ≥ 0.3: background 5,912, military-support-vehicle 2,187, smallvehicle 1,628, logistic 161, camo 108, tank 57, aerial 40, radar 17, missile 25, arty 6. One radar and one background crop were inspected by eye.

## GPU change again: V100, float16

The container is now on an **NVIDIA V100 32 GB**. The V100 has no native bfloat16: the bf16 scorer ran at about 46 s per box (13 rows in 10 minutes), which would be about 130 h per model. `score_likelihood.py` now reads `VLM_DTYPE` (default bfloat16, unchanged for earlier runs) and has `--out-dir`; experiment 27 uses float16, at about 1.06 s per box.

float16 check: V0 on 300 GT boxes from experiment 28 (all 51 radar/missile + 249 random others), V100 float16 versus L4 bfloat16. Source: `reports/FP16_V100_VS_BF16_L4.json`.

| Check | Result |
|---|---|
| Rows with NaN | 0 |
| Same most-probable class | 295/300 |
| Same greedy answer | 289/300 |
| Median / 95th-percentile change in log-probability of the top class | .019 / .118 |
| Rank correlation of p(radar)+p(missile) | .998 |
| Radar-or-missile AP on these 300 | .862 (fp16 V100) vs .865 (bf16 L4) |
| Greedy radar-or-missile calls | 41 vs 42 |

This is about the size of earlier GPU-to-GPU drift, so float16 is acceptable. All three models in this experiment use float16 on the same V100 and compare fairly with each other; comparisons with experiment 28 (bf16, L4) are approximate.

## Step 3 — VLM scoring (running)

`run_e2e.sh` (tmux `vlm_exp27_e2e`) scores V0 → D2 → D1 one after the other (about 3 h each), runs `scripts/analyze_e2e.py` after each model and writes `COMPLETE`. Report: `reports/E2E.md`.

End-to-end scoring: every kept box plus every missed GT target; a box is a true positive if it is matched (IoU ≥ 0.3, one-to-one) to a GT object of the target class; recall is over all 22 radar / 29 missile. Per model: greedy-equivalent P/R/F1, AP with a paired bootstrap versus V0, best-F1 threshold (test-selected), recall at V0's greedy precision, what the false positives are, and radar-or-missile at IoU ≥ 0.5.

Results: pending.
