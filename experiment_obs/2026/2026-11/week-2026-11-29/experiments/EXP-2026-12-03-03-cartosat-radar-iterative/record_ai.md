# AI experiment record

Human companion: [record.md](record.md)

## Authorization and objective

Task ID: `RN-20261203-cartosat-radar-iterative`

The researcher authorized iterative experiments aimed at improving Cartosat performance while retaining the five Cartosat training scenes and ten-scene GT-box diagnostic. The immediate objective is to determine whether radar failures arise from target scale/context dilution before paying for another full training run.

## Protocol

The first experiment is an inference-only probe on the same 14 Cartosat radar GT boxes using the completed clean explicit-confuser V0 checkpoint. It holds model, prompt, labels and decoding fixed while changing only the paired views: baseline padding 150+500; tighter 60+150; tighter 30+90; duplicated padding-150 close view; and duplicated padding-60 close view. A target-only recall gain is not sufficient: a promising variant must subsequently be scored on all 2,872 candidates to measure false-positive cost.

The ten-scene cohort is already test-selected/exposure-contaminated by prior researcher-approved optimization. Results are diagnostic best-number evidence, not untouched generalization.

## View-probe result and next run

The 70-inference probe completed. Baseline recovered 3/14 radars. Tight 60+150, tight 30+90 and duplicated close-150 each recovered 4/14; duplicated tight-60 remained 3/14. The changes were unstable rather than monotonic: tight 60+150 recovered two baseline misses but regressed one baseline-correct radar. Because target-only recall does not reveal false positives, tight 60+150 is now being evaluated on all 2,872 test candidates before any training recipe is changed.

A second arm is queued behind that full-cohort evaluation: fresh-base training on the unchanged clean corpus with the same language/merger LoRA plus LoRA on only vision blocks 23–26. Language/merger LR remains 1e-4; vision LR is 1e-5. It includes preflight and one-step smoke tests, then dev and baseline-view test evaluation. This isolates vision adaptation from view changes and data changes.

A third arm is queued after V1: the original frozen-vision text+merger recipe trained from the untouched base on tight+close view pairs. Existing clean close crops are center-trimmed by 90 pixels per side, approximating padding 60 while retaining the original close-150 crop as the second view. The test uses exact source-rendered padding-60 plus padding-150 views. This isolates train/inference view alignment from vision adaptation.

The final factorial arm is queued after V2: tight+close training and inference plus top-four vision LoRA. After its test evaluation, an automatic comparison will rank V0 baseline, inference-only tight views, V1 vision-only, V2 tight-training-only and V3 tight+vision by radar F1, with binary target F1 as the tie-breaker. No arm uses the contaminated experiment-19 checkpoint.

## Launch state

All code compiled and all shell wrappers passed syntax checks. The first detached wrapper attempt exposed a missing executable bit and exited before any work; execute permissions were corrected and all sessions were restarted. Current serial sessions are `cartosat_radar_full_tight` (active), `cartosat_top4_vision_queue`, `cartosat_tight_train_queue`, and `cartosat_tight_top4_queue` (waiting on completion markers). At the latest observation, the full tight-view builder had completed 2,253/2,872 images; the GPU was idle pending inference. Estimated end-to-end queue duration is roughly 8–10 hours, based on the earlier 1.8-hour training runtime plus dev/test inference for each of three new adapters. This is an estimate, not a completion claim.

## 2026-12-04 reconciliation

Two controlled arms completed:

| Arm | Radar P/R/F1 | Missile P/R/F1 | Binary target P/R/F1 |
|---|---:|---:|---:|
| Clean V0 baseline | .214/.214/.214 | .284/.633/.392 | .321/.591/.416 |
| Tight inference only | .078/.286/.123 | .110/.433/.176 | .148/.568/.235 |
| V1 top-four vision | .167/.143/.154 | .225/.533/.317 | .277/.523/.362 |

Neither intervention improved the baseline. Tight inference gained one radar TP but added 36 radar FP, and V1 vision LoRA lost one radar TP.

V2 completed data generation (11,000 train rows, 982 dev rows) but stopped before training because `reports/` did not exist when the imported trainer wrote its loss-mask audit. The builder and a build-skipping resume wrapper were fixed; `cartosat_tight_train_resume` is active. V3 remains waiting on V2's completion marker. No V2/V3 metric is yet claimed.

## Final outcome

The recovered V2 and queued V3 both completed at 1,375 optimizer steps and evaluated all 982 dev and 2,872 test rows. The complete controlled comparison is:

| Arm | Radar P/R/F1 | Missile P/R/F1 | Binary target P/R/F1 |
|---|---:|---:|---:|
| Clean V0 baseline | .214/.214/.214 | .284/.633/.392 | .321/.591/.416 |
| Tight inference only | .078/.286/.123 | .110/.433/.176 | .148/.568/.235 |
| V1 top-four vision | .167/.143/.154 | .225/.533/.317 | .277/.523/.362 |
| V2 tight train | .250/.143/.182 | .161/.300/.209 | .234/.341/.278 |
| V3 tight + top-four vision | .167/.143/.154 | .196/.367/.256 | .265/.409/.321 |

No arm beat clean V0. Tight inference increased radar recall by one object but introduced excessive false positives. Training on tight views and adapting the top vision blocks reduced target recall. The observed bottleneck is not fixed by view scale or limited vision-LoRA capacity; target-domain radar supervision remains the next data-level variable. Full evidence: `/sfs/vlm_qwen/experiments/2026-12-03/24_cartosat_tight_top4/reports/FINAL_COMPARISON.md`.
