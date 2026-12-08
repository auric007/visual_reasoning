# EXP-2026-12-08-01 — exact class probabilities on the cartosat_v7 test (V0, D1, D2)

Companion of [record.md](record.md). Author: Claude Code. Task ID: RN-20261207-claude-onboarding.

Status: **complete** (launched 8 December 2026, about 19:45 IST; finished 9 December 2026, 00:54 IST, NVIDIA L4). Code: `experiments/2026-12-08/28_v7_class_likelihood/`.

## Request

The researcher asked to run the likelihood scoring on cartosat_v7: does D2's extra radar/missile recall survive at V0-level precision once a confidence threshold is applied?

## Method

- **Test:** `cartosat_v7/test`, 17 scenes, 5,287 scored GT boxes (radar 22, missile 29). Crops re-rendered with experiment 25's recipe (in-memory UP42-matched RGB, close pad 150 + context pad 500, cyan target, gray neighbours, no text). The old `cartosat_test/images2x_up42matched` reference PNGs no longer exist, so the v7 crops are checked byte-for-byte against experiment 25's v6 crops of the same objects instead.
- **Models:** V0 (experiment 20), D1 and D2 (experiment 26), unchanged adapters.
- **Score:** each of the 11 classes is scored as the exact probability of its full answer string `<answer>c</answer><|im_end|>` given the prompt, tokenized exactly as in training. One prompt pass fills the KV cache; the 11 answers are scored in one batched pass on that cache.
- **Validation (V0, v6 crops):**
  - Cached scores equal a plain full-sequence forward within bf16 rounding (same top class on 4/4 rows; same probabilities to 3 decimals on 2 rows, up to about 0.02 apart on the other 2).
  - The 11 answers carry at least 0.992 of the probability mass on every checked box.
  - Top class versus saved greedy answer: 271/300. Greedy decoding is not the same as picking the most probable answer: three classes (military-support-vehicle, tank, aerial) merge `>` with their first letter, so greedy first chooses between `>` (8 classes summed) and those three. Simulating that token tree from the scores reproduces 285/300 saved greedy answers; the rest are near-ties.
- **Analysis:** per model and target (radar, missile, radar-or-missile = p(radar)+p(missile)):
  - greedy-equivalent P/R/F1;
  - average precision (AP), with a paired bootstrap of the AP difference versus V0;
  - best-F1 threshold (chosen on this test, optimistic);
  - recall at V0's greedy precision;
  - TP at V0's number of predicted positives.

## Crop check (passed)

v7 build: 5,287 rows; class counts equal the v7 README (MSV 2,583, smallvehicle 2,044, logistic 304, camo 174, tank 83, aerial 42, missile 29, radar 22, arty 6). Every v7 row has a unique v6 twin by box coordinates. Close crops: 5,275 byte-identical, 12 different; context crops: 5,254 identical, 33 different. All differences are in the two scenes where v7 removed camo-net boxes (268895131: 28, 2691465111: 17), so only gray neighbour boxes changed. Source: `reports/CROP_CHECK_V6_V7.json`.

## GPU change and recovery

The container restarted at 15:31 IST on 8 December and came back on an **NVIDIA L4 (23 GB)** instead of the A100 80GB. Experiments 25 and 26 ran entirely on the A100 (all training records say A100; experiment 26 finished at 14:57 IST, before the restart). On the L4 only one 8B model fits: the parallel D1/D2 scorers failed with CUDA out-of-memory at load (logs kept as `logs/score_D1_oom_parallel_L4.log`, `score_D2_...`). V0 kept running; `run_rest.sh` (tmux `vlm_exp28_rest`) scores D1 and D2 one after the other, then runs the analysis. All three models are scored on the same L4, so they compare fairly with each other; comparisons with the A100 greedy numbers are approximate (bf16 numerics differ between GPUs). The 300-row greedy check above was also scored on the L4 against A100 greedy answers, which explains part of its 15 mismatches.

Speed on the L4: about 1.13 s per box, about 1.65 h per model, so about 5 h in total.

## Results

All on the cartosat_v7 GT-box test: 5,287 boxes, 22 radar, 29 missile; NVIDIA L4. Scores: radar = p(radar), missile = p(missile), radar-or-missile = p(radar)+p(missile). "Greedy" = token-tree simulation of the model's normal answer. AP = average precision (threshold-free). Best-F1 thresholds are chosen on this test, so they are optimistic. AP intervals: paired bootstrap over boxes, 2,000 resamples. Source: `experiments/2026-12-08/28_v7_class_likelihood/reports/LIKELIHOOD_V7.md`.

| Target | Model | Greedy TP/FP/FN | Greedy F1 | AP | AP − V0 [95% CI] | Best threshold: P/R/F1 (TP/FP) |
|---|---|---|---:|---:|---|---|
| Radar | V0 | 6/18/16 | .261 | .166 | — | .216/.500/.301 (11/40) |
| Radar | D1 | 8/22/14 | .308 | .180 | +.014 [−.069, +.105] | .321/.409/.360 (9/19) |
| Radar | D2 | 11/44/11 | .286 | .186 | +.020 [−.057, +.116] | .324/.500/.393 (11/23) |
| Missile | V0 | 26/66/3 | .430 | .605 | — | .633/.655/.644 (19/11) |
| Missile | D1 | 26/80/3 | .385 | .569 | −.036 [−.159, +.109] | .565/.897/.693 (26/20) |
| Missile | D2 | 24/146/5 | .241 | .574 | −.031 [−.191, +.119] | .720/.621/.667 (18/7) |
| Radar-or-missile | V0 | 38/78/13 | .455 | .498 | — | .493/.667/.567 (34/35) |
| Radar-or-missile | D1 | 38/98/13 | .406 | .484 | −.015 [−.108, +.088] | .579/.647/.611 (33/24) |
| Radar-or-missile | D2 | 40/185/11 | .290 | .516 | +.018 [−.087, +.129] | .550/.647/.595 (33/27) |

Recall kept at V0's greedy precision: radar (P ≥ .250) V0 .318, D1 .409, D2 .500; missile (P ≥ .283) .931, .931, .828; radar-or-missile (P ≥ .328) .784, .765, .765.

Radar-or-missile precision at fixed recall (TP/FP):

| Model | R ≥ .50 | R ≥ .60 | R ≥ .70 | R ≥ .80 | R ≥ .90 |
|---|---|---|---|---|---|
| V0 | .578 (26/19) | .517 (31/29) | .404 (36/53) | .151 (41/230) | .032 (46/1383) |
| D1 | .565 (26/20) | .585 (31/22) | .462 (36/42) | .154 (41/225) | .040 (46/1094) |
| D2 | .650 (26/14) | .554 (31/25) | .480 (36/39) | .068 (41/558) | .027 (46/1642) |

### Reading

- **A threshold fixes most of the default over-acceptance.** Requiring high p(radar)+p(missile) lifts radar-or-missile F1 from .455 to .567 (V0), .406 to .611 (D1) and .290 to .595 (D2). D2's default answer is the worst, but after a threshold it is close to the others. The default answers are too eager on Cartosat for all three models.
- **No model ranks targets clearly better.** Every AP difference from V0 is within ±.04 and every 95% interval includes zero. With 22 radar and 29 missile objects the test cannot separate these models.
- **Radar is the one place D2 keeps its gain.** At V0's radar precision, D2 still finds 11/22 radars versus V0's 7 (recall .500 vs .318), and its best radar F1 is the highest (.393 vs .301). The differences are 2–4 objects, so this is a lead, not a proof.
- **Missile does not benefit from D1 or D2;** V0 ranks missiles slightly best (AP .605).
- **The ceiling is the ranking itself.** Above about 80 % radar-or-missile recall, precision collapses for all models (.07–.15): the last 20 % of targets score lower than hundreds of confusers. Radar AP below .2 means real radars are not separated from confusers by any of these models.
