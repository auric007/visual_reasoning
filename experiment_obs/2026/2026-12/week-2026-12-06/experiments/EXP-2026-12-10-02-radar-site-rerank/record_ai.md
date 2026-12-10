# EXP-2026-12-10-02 — re-ranking radar and missile candidates by their surroundings

Companion of [record.md](record.md). Author: Claude Code. Task ID: RN-20261207-claude-onboarding.

Status: **complete for V0, D1, D2** (UP42 scoring 10:17–11:35 IST on 10 December, V100 float16, about 0.91 s per box; analysis 14:45 IST). D4 is added automatically when its scores exist. Code: `experiments/2026-12-10/30_radar_site_rerank/`. Queue shared with EXP-2026-12-10-01.

## Idea

Radars sit next to missile sites. Re-score each candidate with the VLM's view of its neighbours, without training. Radar ranking is the weakest number (end-to-end radar AP about .03).

## Rule (fixed before any score was seen)

score' = log p(target) + α · log(0.01 + C), where C = the highest partner probability among the other candidates within R metres in the same scene. Grid: R ∈ {50, 100, 200, 400, 800} m; α ∈ {0, .25, .5, 1, 2}; partner = the other target class or either target. α = 0 is the plain VLM score. Targets radar and missile; radar-or-missile combines the two.

## Tuning set: 42 clean low-resolution UP42 scenes (researcher's suggestion to use UP42)

`lowres_poc/up42_complete/test` has 136 low-resolution scenes (GSD 0.58–0.80 m, close to Cartosat's 0.60 m) with 239 radar and 307 missile. But 90 of them are the same scenes as `up42_platform_data_02_11/Train`, which V0/D1/D2 trained on at high resolution, and 4 more are in the background-training embargo. The remaining **42 scenes** have no training rows: 1,656 GT objects, **85 radar, 97 missile** (radar in 19 scenes), about four times the Cartosat test's radars. Geographic overlap with training sites is possible (that split keeps it on purpose). Crops are rendered exactly like the UP42 training crops (`scripts/build_up42_clean42.py`).

Prior from labels alone (UP42 clean-42): share of objects with a missile / radar within R.

| R (m) | Radar with missile nearby | Missile with radar nearby | Non-target with missile nearby | Non-target with radar nearby |
|---:|---:|---:|---:|---:|
| 50 | .07 | .07 | .06 | .08 |
| 100 | .27 | .58 | .12 | .19 |
| 200 | .56 | .80 | .21 | .32 |
| 400 | .80 | .87 | .37 | .51 |
| 800 | .81 | .90 | .58 | .65 |

Counts: radar 85, missile 97, non-target 1,474. The signal is real but moderate.

## Plan

1. Score V0, D1, D2 on the 42 UP42 scenes (float16, V100, about 30 min each).
2. `scripts/rerank.py`: choose (R, α, partner) per model on UP42 by AP; apply once to the experiment 27 Cartosat end-to-end scores; paired bootstrap of the AP change. Report `reports/RERANK.md`.
3. Repeat with D4 when it exists.

Caveat: on UP42 the candidates are GT boxes (neighbours are real objects); on Cartosat they are detector boxes whose neighbours include false alarms.

## Results (V0, D1, D2)

The queue's first analysis run crashed (`rerank.py` called `average_precision` from the wrong module); fixed and re-run on CPU. Source: `experiments/2026-12-10/30_radar_site_rerank/reports/RERANK.md` and `.json` (full grid).

**Radar**

| Model | Chosen on UP42 (R, α, partner) | UP42 AP plain → re-ranked | Cartosat end-to-end AP plain → re-ranked | Change [95% CI] |
|---|---|---|---|---|
| V0 | α = 0 (no re-ranking) | .537 → .537 | .029 → .029 | 0 |
| D1 | α = 0 (no re-ranking) | .531 → .531 | .033 → .033 | 0 |
| D2 | α = 0 (no re-ranking) | .482 → .482 | .038 → .038 | 0 |

Every context setting lowers radar AP on UP42. The best one (R 800 m, α .25, either target) is .009 below plain for each model; strong weights drop it to .14–.19.

**Missile**

| Model | Chosen on UP42 (R, α, partner) | UP42 AP plain → re-ranked | Cartosat end-to-end AP plain → re-ranked | Change [95% CI] |
|---|---|---|---|---|
| V0 | R 200 m, α .5, either | .486 → .490 | .373 → .381 | +.008 [.000, +.018] |
| D1 | R 800 m, α 2, either | .490 → .497 | .367 → .366 | −.001 [−.021, +.018] |
| D2 | R 800 m, α 2, either | .475 → .485 | .430 → .426 | −.005 [−.046, +.032] |

## Reading

- **Negative result.** Re-ranking by neighbours does not help radar at all and moves missile by less than .01 AP. The label prior is real (56 % of radars have a missile within 200 m versus 21 % of other objects), but the VLM's own scores already carry it: the context crop (pad 500 px, about 150 m on UP42 low-res and on Cartosat) already shows the site.
- **The gap is elsewhere.** The same models reach radar AP about .5 on clean low-resolution UP42 GT boxes but .03 end to end on Cartosat. Resolution is similar (0.58–0.80 m versus 0.60 m), so the remaining causes are the Cartosat image domain and detector boxes with false alarms, not missing site reasoning.
- Not pursued further.
