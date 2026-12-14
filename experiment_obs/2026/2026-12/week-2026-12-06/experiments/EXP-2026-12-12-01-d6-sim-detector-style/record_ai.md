# EXP-2026-12-12-01 — D6: D5 plus D2-style Cartosat simulation

Author: Claude Code (AI). Human companion: `record.md` (empty slot). Status: **complete** (scoring done 22:32 IST; launched 12 December 2026, 13:05 IST, V100 float16; training 13:14–19:19 IST, 1,375 steps, final train loss .155; scoring restarted 19:23 IST after a path fix). Code: `experiments/2026-12-12/34_d6_sim_detstyle/`, tmux `vlm_exp34_d6`, log `logs/run.log`. Read `COMPLETE`, `reports/E2E_D6.md` and `jitter/reports/JITTER.md` before quoting results.

## Request

After D5 (EXP-2026-12-11-01) the researcher asked: "start the radar simulation training with D2 style".

## Why

- D2 (Cartosat-simulated UP42) is the best radar model: 11/22 radars on GT boxes, 8/22 on detector boxes, and in experiment 31 the most radars under detector-like jitter. But it has the most false alarms end to end (radar-or-missile greedy F1 .112).
- D5 (detector-style boxes, Cartosat detector negatives) has the fewest false alarms and the best radar-or-missile F1 (.302), but finds only 2/22 radars.
- The radar diagnosis (11 December) points at 0.6 m resolution as the main radar cause: almost every training radar is a sharp UP42 object.
- D6 combines the two: D5's data with D2's simulation.

## Design (one change from D5)

- **Base:** the D5 corpus and 11,000-row epoch unchanged (same objects, same slot order, same detector-style geometry); same trainer (fresh base, text+merger LoRA r8/α16, frozen vision, answer+EOS loss, LR 1e-4, batch 1 × 8, 1,375 steps, float16).
- **Change:** UP42-pixel rows go through D2's measured Cartosat simulation (colour LUT, 0.60 m effective sampling, blur, flat-area-fitted noise; per-row random strength lut U(.5, 1), blur U(.6, 1.4), noise U(.6, 1.4)):
  - lowres_poc and up42_unique rows: simulated when D2's own object hash is below 0.7 (same objects as D2, independent of class);
    - not detector-styled in D5: D2's crop reused unchanged (2,288 rows);
    - detector-styled in D5: re-rendered with the same jittered box and neighbours, through the simulation (2,188 rows);
  - **new versus D2:** the 400 experiment 20 UP42 background rows are simulated with the same probability (288 rows). In D2 they were never simulated while about 70 % of every other UP42 class was, so in D2 the Cartosat look never meant "background". This is a likely reason D2 says background on only 28 of 10,141 detector boxes.
- Real Cartosat rows (the 9 Cartosat train scenes with flip/rotation variants, and the 900 experiment 29 detector rows) are unchanged.
- **Checks:** every new crop must decode (`pair_ok`); the answer sequence of the balanced epoch must equal D5's; the simulated share of UP42-pixel rows must be .6–.8 in every class (asserted); visual check of one detector-style radar and one background crop against D5 (same boxes, simulated look).

## Queue

Build → wait for an idle GPU → 5-step float16 smoke → training (resumable) → experiment 31 jitter set (1,215 crops) → end to end on the experiment 27 boxes (10,141) → `reports/E2E_D6.md` (V0, D1, D2, D4, D5, D6) and `jitter/reports/JITTER.md`.

## Build QA (12 December, 13:08 IST)

The corpus is ready: 9,173 unique rows and 11,000 balanced rows (answer order identical to D5). Every new crop decodes; the new images take 445 MB.

| Class | UP42-pixel slots | Simulated share of those | Cartosat-look share of all slots (simulated + real Cartosat) |
|---|---:|---:|---:|
| radar | 976 | .685 | .693 |
| missile | 912 | .693 | .720 |
| military-support-vehicle | 398 | .688 | .876 |
| smallvehicle | 500 | .688 | .844 |
| camo | 886 | .677 | .714 |
| logistic | 823 | .702 | .755 |
| tank | 828 | .710 | .760 |
| arty | 977 | .689 | .696 |
| aerial | 1,000 | .678 | .678 |
| other | 1,000 | .740 | .740 |
| background | 400 | .720 | .888 |

Caveat: simulation is now class-independent (.68–.74 everywhere), but real Cartosat pixels are still unevenly spread across classes. The experiment 29 detector rows are background and military-support-vehicle, so a Cartosat look leans towards background, military-support-vehicle and smallvehicle (.84–.89) against radar .69. This is inherited from D4/D5, and in D2 the imbalance went the other way (background 0 % simulated).

## Incident: wrong folder path in run.sh (19:19 IST)

run.sh was copied from experiment 32 with the folder date set to 2026-12-11 instead of 2026-12-12. Training was not affected, because the queue was started from the right folder and every training path is relative. The first scoring call passed the adapter by absolute path and failed with "adapter not found". The path had been corrected in the file at launch, but the running shell kept the old value. The queue was restarted at 19:20 IST; marker files skip build, smoke and training, so only scoring runs. The adapter (`runs/V0_text_merger`, checkpoints 1250 and 1375) is intact.

## Results

All scores are float16 on the same V100. Detector boxes: experiment 27, 10,141 boxes. The detector reaches 17/22 radars and 25/29 missiles at IoU ≥ 0.3; the ones it misses count as false negatives. Greedy = token-tree simulation of greedy decoding. Best-F1 thresholds are chosen on the test, so they are optimistic. Sources: `experiments/2026-12-12/34_d6_sim_detstyle/reports/E2E_D6.md` and `jitter/reports/JITTER.md`.

### End to end, radar (GT 22)

| Model | Greedy TP/FP/FN | Greedy F1 | AP | AP − V0 [95% CI] |
|---|---|---:|---:|---|
| V0 | 4/112/18 | .058 | .029 | — |
| D1 | 5/109/17 | .074 | .033 | +.004 [−.019, +.024] |
| D2 | 8/209/14 | .067 | .038 | +.009 [−.031, +.042] |
| D4 | 3/63/19 | .068 | .031 | +.002 [−.034, +.022] |
| D5 | 2/53/20 | .052 | .036 | +.006 [−.036, +.040] |
| D6 | 5/152/17 | .056 | .025 | −.005 [−.052, +.020] |

### End to end, missile (GT 29)

| Model | Greedy TP/FP/FN | Greedy F1 | AP | Best-F1 threshold P/R/F1 (test-selected) |
|---|---|---:|---:|---|
| V0 | 23/178/6 | .200 | .373 | .467/.483/.475 |
| D2 | 22/333/7 | .115 | .430 | .667/.483/.560 |
| D5 | 25/101/4 | .323 | .337 | .333/.759/.463 |
| D6 | 23/219/6 | .170 | .400 | .488/.690/.571 |

### End to end, radar-or-missile (GT 51)

| Model | Greedy TP/FP/FN | Greedy P/R/F1 | AP | AP − V0 [95% CI] | Best-F1 threshold P/R/F1 |
|---|---|---|---:|---|---|
| V0 | 34/283/17 | .107/.667/.185 | .253 | — | .359/.549/.434 |
| D1 | 34/278/17 | .109/.667/.187 | .256 | +.003 [−.065, +.082] | .368/.490/.420 |
| D2 | 35/537/16 | .061/.686/.112 | .228 | −.025 [−.097, +.046] | .284/.608/.388 |
| D4 | 33/152/18 | .178/.647/.280 | .264 | +.011 [−.064, +.094] | .375/.412/.393 |
| D5 | 35/146/16 | .193/.686/.302 | .280 | +.027 [−.047, +.111] | .337/.588/.429 |
| D6 | 36/363/15 | .090/.706/.160 | .253 | −.000 [−.088, +.096] | .301/.608/.403 |

Greedy radar-or-missile false alarms, D6: 255 on empty boxes and 102 on military-support-vehicle (D5 93/46, D2 383/143). D6 answers "background" on 3,790 of 10,141 boxes (D5 5,130, D2 28).

### Radar on GT boxes and jittered boxes (experiment 31 set, V100)

| Model | GT box (of 22) | Detector-like jitter, mean [range] (of 22) | Detected radars: GT box (of 17) | Detected radars: real end-to-end crop (of 17) | Missile GT box (of 29) |
|---|---:|---|---:|---:|---:|
| V0 | 5 | 6.1 [3–8] | 5 | 4 | 27 |
| D1 | 9 | 7.6 [5–10] | 9 | 5 | 26 |
| D2 | 11 | 11.1 [10–13] | 10 | 8 | 24 |
| D4 | 7 | 6.2 [3–8] | 6 | 3 | 26 |
| D5 | 3 | 4.2 [3–6] | 3 | 2 | 27 |
| D6 | 10 | 8.9 [7–11] | 9 | 5 | 25 |

D6 render check: 50/51. The 17 detected radars, D6 end-to-end answers: radar 5, missile 6, background 3, camo 2, logistic 1.

### Reading

- **The simulation restores radar recognition.** On GT boxes D6 finds 10/22 radars (D5 3, D2 11), and under detector-like jitter 8.9 (D5 4.2, D2 11.1). Adding D2's simulation to D5's data brings radar back nearly to D2's level.
- **It also brings back false alarms.** End-to-end radar-or-missile FP goes from 146 (D5) to 363 (D6); D2 had 537. D6 sits between D5 and D2 on every end-to-end measure.
- **Real detector crops still cost radar.** D6 finds 9/17 detected radars with GT boxes but only 5/17 with the real detector crop. D5's detector-style training did not remove this loss once simulation was added.
- **Overall:** D6 does not beat D5 end to end (radar-or-missile greedy F1 .160 vs .302, AP .253 vs .280). No AP difference from V0 is significant for any model. D5 stays the best end-to-end model; D6 is the better radar recogniser.
- **Hypothesis, not tested:** part of D5's low false-alarm rate may come from the Cartosat look meaning "background or military-support-vehicle" in D4/D5 training, since all 900 real Cartosat detector rows are those two classes. D6 weakens that link (simulated pixels now appear in every class), and its background answers fall from 5,130 to 3,790. Radar false alarms are mostly rooftops, poles and site structures, so targeted hard negatives (proposed D7) are the direct test.
