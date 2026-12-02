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

Implementation tests passed. Preparation produced exactly 3,933 candidates across 15 scenes with the expected class totals. A two-row GPU smoke test passed at 1.04 seconds per row after model loading. The first preparation attempt exposed one missing optional dependency (Shapely); it was removed without changing the project environment, and strict polygon geometry tests pass.

The full inference completed normally with 3,933 unique predictions, no missing/extra IDs and no invalid formats.

| Cohort | Class | Support | TP | FP | FN | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| All scored GT boxes | radar | 15 | 8 | 172 | 7 | 0.044 | 0.533 | 0.082 |
| All scored GT boxes | missile | 35 | 22 | 245 | 13 | 0.082 | 0.629 | 0.146 |
| All scored GT boxes | other | 3,883 | 3,339 | 12 | 544 | 0.996 | 0.860 | 0.923 |
| Outside POC-training footprints | radar | 5 | 0 | 105 | 5 | 0.000 | 0.000 | 0.000 |
| Outside POC-training footprints | missile | 2 | 0 | 98 | 2 | 0.000 | 0.000 | 0.000 |
| Outside POC-training footprints | other | 2,654 | 2,354 | 6 | 300 | 0.997 | 0.887 | 0.939 |

Original report: `/sfs/vlm_qwen/experiments/2026-12-02/16_cartosat_gtbox_c1/reports/FINAL.md`. Per-scene details and raw-class false-positive breakdown are saved beside it.

## Decision and next proposal

C1 has poor external-stream radar/missile precision despite moderate full-cohort conditional recall. Most target support is at POC-training footprints, and the small geographically cleaner target cohort was entirely missed. This benchmark is suitable as a fixed baseline for the later Stage1-box evaluation, which must remain a separate end-to-end experiment.

## SOC-wise follow-up

Exact row-level joins to detailed-label column 22 produced the following descriptive breakdown:

| SOC | Objects | Radar P/R/F1 | Radar TP/FP/FN | Missile P/R/F1 | Missile TP/FP/FN |
|---|---:|---|---|---|---|
| Pixels | 3,621 | .041/.778/.077 | 7/166/2 | .064/.696/.117 | 16/235/7 |
| Site | 279 | .167/1.000/.286 | 1/5/0 | .143/.333/.200 | 1/6/2 |
| Third_Party | 21 | .000/.000/.000 | 0/1/2 | .000/.000/.000 | 0/4/3 |
| Temporal | 12 | undefined/.000/.000 | 0/0/3 | 1.000/.833/.909 | 5/0/1 |

The non-Pixels target denominators are tiny and the current data documentation does not define SOC semantics. Source: `/sfs/vlm_qwen/experiments/2026-12-02/16_cartosat_gtbox_c1/reports/SOC_METRICS.md`.

### Pixels missile Functionality split

| Functionality | Missile GT | TP | FN | Recall | Wrong prediction |
|---|---:|---:|---:|---:|---|
| Launcher | 13 | 12 | 1 | 92.3% | one radar |
| Transloader | 5 | 4 | 1 | 80.0% | one radar |
| Transporter | 5 | 0 | 5 | 0.0% | three radar, two other |

Of 235 Pixels-SOC missile false positives, 231 have Functionality `Nil` and four have `Support`; none are annotated as Launcher, Transloader or Transporter. Source: `/sfs/vlm_qwen/experiments/2026-12-02/16_cartosat_gtbox_c1/reports/PIXELS_MISSILE_FUNCTIONALITY.md`.

#### Functionality × Is_Empty(ML)

| Functionality | Is_Empty | GT | TP | FN | Recall |
|---|---|---:|---:|---:|---:|
| Launcher | Yes | 0 | 0 | 0 | undefined |
| Launcher | No | 12 | 11 | 1 | 91.7% |
| Launcher | Nil | 1 | 1 | 0 | 100% |
| Transloader | Yes | 0 | 0 | 0 | undefined |
| Transloader | No | 0 | 0 | 0 | undefined |
| Transloader | Nil | 5 | 4 | 1 | 80.0% |
| Transporter | Yes | 0 | 0 | 0 | undefined |
| Transporter | No | 0 | 0 | 0 | undefined |
| Transporter | Nil | 5 | 0 | 5 | 0.0% |

The subgroup counts sum exactly to the existing 13 Launcher, five Transloader and five Transporter GT objects.

## Lossless review UI — running implementation

Task `RN-20261202-cartosat-review-ui` is building a read-only local browser interface under the experiment `ui/` directory. It will filter all 3,933 predictions by detailed attributes and classification outcome, and derive lossless unscaled crops from the original `images2x` PNGs with separate overlays. The required acceptance case is `SOC=Pixels`, `Functionality=Transloader`, `Is_Empty=Nil`, `GT=missile` → five rows, four correct and one missed. Port 8766 is reserved for loopback preview. Final status and tests are pending.

### UI completion

The UI is complete and running loopback-only in tmux `cartosat_c1_ui` on port 8766. Its critical preset returns exactly five Transloader+Nil missile instances, with four correct and one predicted radar. Six unit tests pass, live API/crop smoke tests pass, all source PNG encodings are compatible, and traversal probes return 404. Lossless crops preserve original raster pixels; overlays are browser SVG. Source and run instructions: `/sfs/vlm_qwen/experiments/2026-12-02/16_cartosat_gtbox_c1/ui/README.md`.
