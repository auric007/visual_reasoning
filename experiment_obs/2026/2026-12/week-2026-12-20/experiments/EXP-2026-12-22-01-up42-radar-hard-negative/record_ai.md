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

## SPA mapping and context-first framing — 17:40 IST

Two recipe changes were applied on user instruction before training started.

1. **SPA now maps to tank**, not other. Builder mapping is `RAW_OVERRIDES = {"spa": "tank"}`; config records it. Fit pools after Delete exclusion: tank 1,777 unique, other 501 unique. `other` now needs about 2x geometry repetition to fill 1,000 rows, which is a diversity cost recorded here. The pre-registered fit/dev scene split was not re-selected.
2. **Context-first framing.** Close view padding 150→260 native px with cap 512→448; context padding 500→900 with cap 1024. The wider view covers about 1.8x more ground linearly at unchanged token budget. Prompt wording changed to "closer crop ... wider view ... surroundings and neighbouring objects" in both the builder and `score_candidates.py`.

Arm A was rebuilt in `delete_masked_v3_context` (10,000 rows, 1,000/class, 8,000 shared + 1,000 other + 1,000 background). Background polygons were reused unchanged from the fully reviewed v2 build; only crops were re-rendered. Recheck under the new framing covered 200 sheet thumbnails and 8 full-resolution crops; two backgrounds were replaced (one straddled black nodata, one sat on an ambiguous bright structure). Preflight passed: 10 classes exact, largest pair 1,311 tokens, new manifest SHA-256 `42586208b86148df865ef0b78b8e7c75384f3201e2f83a5636bc18d96745e6cc`.

Detector progress at this point: 74/359 Train scenes, roughly 0.5 min/scene, implying about **3.1 h** total rather than the 5–6 h L40S estimate.

Test115 candidate boxes: the released HYBRID set covers all 116 Test scenes (18,594 raw / 9,418 deployed boxes). These are Stage2 HYBRID predictions, **not** class-agnostic Stage1 spotter boxes; Stage1 n0005 boxes exist only for the historical clean67 cohort.

## Autonomous queue — 19:38 IST

The pipeline is now queued sequentially in tmux `vlm_exp35_queue` (`run_queue.sh`, log `logs/queue.log`). Stages, each skipped when its completion marker exists:

1. Wait for detector process; require 359/359 `pred_all_c05` files.
2. `build_arm_b.py`: shared 8,000 positives plus 1,000 other-class rows (detector-hit objects prioritised) and 1,000 mined detector FP boxes with zero GT-polygon intersection and no Delete overlap; renders v3 crops and 20 review sheets. Selftested on the 60 fit scenes available at the time: 2,665 FP candidates after geometry+nodata screens.
3. `make_candidates.py --split dev`: cross-class IoU 0.40 dedup, Delete-centre filter, gold annotation, v3 rendering; selftested on one dev scene (143 candidates).
4. Arm A preflight, 5-step smoke, full 1,250-step training.
5. Gate: `reports/ARM_B_VISUAL_REVIEW.json` must be PASS (AI visual review of mined backgrounds; cannot be auto-approved).
6. Arm B preflight, smoke, training.
7. Score Arm A and Arm B on dev candidates with exact ten-class likelihoods.
8. `analyze_dev.py` writes `reports/DEV_RESULTS.json`.

The only manual gate is step 5; it is reached during Arm A training, so review time does not extend the critical path if done in that window.
