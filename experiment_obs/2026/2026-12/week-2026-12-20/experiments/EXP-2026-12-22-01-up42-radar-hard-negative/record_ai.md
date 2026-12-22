# EXP-2026-12-22-01 — UP42-Radar-HN1

Author: AI agent (Kimi K3.1 Pro). Human companion: [record.md](record.md). Status: **running — preflight**; no training or evaluation result yet. Actual work date: 22 December 2026.

## Request and design

Task `up42-radar-next-experiment-20261222`. At 16:35 IST the researcher explicitly authorized starting the proposed UP42-only experiment and requested an ETA. Question: do Train-only mined hard negatives improve end-to-end radar precision/recall over a generic-background class-only model and detector-only, with identical positives and optimization?

Only `/sfs/data/up42_platform_data_02_11` is allowed. No Cartosat data and no previous evaluation-error rows enter training. The eight parent classes are supplemented by `other` and `background`; SPA maps to `other`, not arty. Train/development splitting occurs before augmentation and groups intersecting geographic footprints. Test1/Test2 remain outside selection. Final Test115 is conditional on a development win and a frozen recipe/operating point.

Arm A: GT/jittered positives + generic reviewed Train backgrounds. Arm B: identical positives + Train-only detector false positives and difficult labelled non-radar objects. Primary comparison: development end-to-end radar AP and PR curve, with recall at precision ≥.85 and precision at recall ≥.60. Development target: recall ≥.60 at precision ≥.85 plus AP above both controls. Candidate recall is a prerequisite ceiling. This target is not a forecast.

## Setup and execution

Run root: `/sfs/vlm_qwen/experiments/2026-12-22/35_up42_radar_hard_negative/`. Code root is unversioned. Notebook metadata is separate: `/sfs/markdown-sync/git/vlm_qwen`, HEAD `66526bae5246a0f71a7db2b62b49a67f239bc882` at launch.

Planned model: fresh Qwen3-VL-8B-Instruct, language+merger LoRA r8/alpha16/dropout .05, frozen vision blocks, class-only answer+EOS, close cap 512 and context cap 1024, one epoch, 1,000 rows per class (10,000 rows, 1,250 optimizer steps per arm), batch 1 × accumulation 8, LR 1e-4 cosine, warmup .03, seed 20261222. V100 execution will use float16 with loss scaling and float32 trainable LoRA weights.

Initial environment observation at 16:35 IST: one idle Tesla V100-PCIE-32GB, no compute process; only unrelated `teleport-agent` tmux session, preserved. `/sfs` had 4.7 GB free, so scratch crops/intermediate checkpoints use `/tmp/opencode/up42_radar_hn1` (about 359 GB free on overlay). Final adapters/reports/manifests remain under the run root. Scratch is ephemeral.

Initial command after writing the configuration and split builder:

```bash
/sfs/envs/yolo_models/bin/python scripts/make_split.py
```

The initial 12–20 hour chat estimate is a planning range only. A phase-specific measured ETA will follow data generation and a five-step GPU smoke test.

## Results and failures

No experiment metrics yet. The earlier system-Python radar count failed because NumPy was absent; that read-only count was successfully rerun with stdlib statistics. This did not affect experiment execution.

## Decision and next proposal

Running preflight only. Preserve all existing jobs and source data. Do not open Test115 for this experiment unless development success is observed and the operating point is frozen.

## Preflight milestones — 22 December 2026

- `make_split.py` completed: 300 footprint-connected site groups; **287 fit scenes / 72 development scenes**, with **337 / 84 radar** before Delete filtering and 139 / 33 radar-bearing scenes. Fit and development are disjoint by whole footprint group. Test labels were not read. Report: `reports/SPLIT.md`.
- Initial Arm A builds failed on three observed implementation issues: a missing `arm_a` output directory on background-only scenes, a truncated JPEG left by the interrupted first attempt, and an empty-label scene from which the code tried to choose a donor object. Fixes were compiled and rerun; no incomplete manifest was accepted.
- A fourth build stopped on `25MAR31023143-S3DS-200014337603_01_P001`, an empty Train scene whose Delete polygon covers the entire image. Full-Delete scenes are now excluded from background mining.
- The Delete audit found 807 fit object centers inside Delete polygons, including eight radar. Following `LABEL_RULES.md`, Delete pixels are blacked out for training and enclosed object centers are excluded. The shared fit radar pool is therefore 329 unique objects, with geometry variants supplying the fixed 1,000-row epoch. Evaluation retains full GT denominators and drops candidate centers in Delete under the documented UP42 P01 convention; this distinction is recorded in `config.json`.
- A complete 10,000-row build passed geometry/file checks. CPU class+EOS preflight passed for all ten classes; largest selected pair was 1,334 tokens under the 2,048 cap. Contact-sheet inspection then found black/nodata background crops. A target-box pixel-quality filter (mean within .02–.98 and standard deviation > .01) was added and the build rerun under `delete_masked_v2_quality`; full training has not started.
- `train_arm.py`, `score_candidates.py`, and `analyze_dev.py` pass syntax checks. A synthetic PR test initially used an incorrect expected FP count; after correcting the test expectation, AP=5/6 and best F1=.8 matched hand calculation. No model result exists.

The first complete build took only a few minutes on the available CPU, but repeated quality corrections mean the ETA remains unmeasured for later stages. The five-step GPU smoke test still gates full training.

## Smoke test and detector launch — 17:02 IST

All 20 Arm A contact sheets (1,000 backgrounds) were inspected. Five ambiguous rows were replaced across two review rounds; final replacements were inspected and accepted. `reports/ARM_A_VISUAL_REVIEW.json` is PASS and records that this is AI visual review, not expert annotation-completeness proof.

The five-step V100 smoke test completed successfully with finite train loss 3.8670 and 18.28 GiB peak allocated memory. Median optimizer-step time was **15.088 seconds**, implying **about 5.24 hours per 1,250-step arm** before save/evaluation overhead. At 17:02 IST the validated Stage2 HYBRID detector job was launched in tmux `vlm_exp35_detector` on all 359 Train scenes, writing only to `/tmp/opencode/up42_radar_hn1/detector_train359` and `logs/detector_train359.log`. The process was observed running. Its 845 MB frozen weights archive was unpacked to scratch; no source config/weight/dataset file was changed.

Candidate-generator exploration found no complete saved Train candidate cache. The validated package estimates about 5–6 hours on L40S; V100 time is unmeasured. Detector weights are Train359-exposed, so development candidate metrics are diagnostics, not unseen-detector generalization. Current full-pipeline planning range: detector 5–6h, Arm A+B training about 10.5h, candidate corpus/evaluation about 1–3h, and optional final all-Train training plus Test115 about 6–8h. Therefore development completion is roughly **17–20h**, and a successful final-test pipeline roughly **23–28h**, subject to measured detector speed and review gates.

## Train↔Test footprint overlap audit — 17:20 IST

The fit/development split guarantees no footprint leakage inside Train, but it does not govern the official Train/Test partition. A direct audit of native raster bounds (EPSG:4326) found **24 intersecting Train↔Test scene pairs**, covering 21 Train and 21 Test scenes. Those overlapping Test footprints contain **32 of 275 Test radar objects (11.6%)**. This is a property of the official UP42 split (same sites, different acquisition dates), not of the new split, and it was not previously documented in this experiment. Consequence: final Test115 radar numbers must not be described as fully unseen-site generalization. No data or split was changed; Test labels remain unread for model selection.
