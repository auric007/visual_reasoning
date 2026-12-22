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
