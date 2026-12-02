# EXP-2026-12-02-01 — C1 class-only on Cartosat GT boxes

Author: AI agent (Codex). Human companion: [record.md](record.md).

## Request and design

Task ID `RN-20261202-cartosat-gtbox-c1`. The researcher explicitly selected the fixed `C1_class_only` checkpoint for a new Cartosat GT-box evaluation. The experiment measures classification conditional on supplied GT boxes; it is not detector-to-VLM end-to-end performance.

## Setup and execution

- Data: `/sfs/data/lowres_poc/cartosat_test`, v5.1; 15 scenes; 3,933 scored objects outside Delete.
- Model: `/sfs/vlm_qwen/global_qwen/models/Qwen3-VL-8B-Instruct` with `/sfs/vlm_qwen/experiments/2026-10-19/08_class_only_fourway_sft/runs/C1_class_only`.
- Taxonomy: radar, missile, and `other` for every remaining scored object. There are no background GT candidates.
- Input: exact C1 close/context crop and exact four-label prompt. The candidate is cyan, annotated neighbours are gray, and the opaque ID is class-neutral.
- Artifacts: `/sfs/vlm_qwen/experiments/2026-12-02/16_cartosat_gtbox_c1/`.
- Code root `/sfs/vlm_qwen` is unversioned; this experiment records exact paths and hashes in its output files.
- Status: full cohort preparation completed and full inference is ready to launch as of 2026-12-02 15:18 IST.

## Results and failures

Implementation tests passed. Preparation produced exactly 3,933 candidates across 15 scenes with the expected class totals. A two-row GPU smoke test passed at 1.04 seconds per row after model loading. The first preparation attempt exposed one missing optional dependency (Shapely); it was removed without changing the project environment, and strict polygon geometry tests pass. Final metrics still require exactly 3,933 predictions.

## Decision and next proposal

Pending observed results. A later Stage1-box evaluation will be a separate experiment when those boxes are supplied.
