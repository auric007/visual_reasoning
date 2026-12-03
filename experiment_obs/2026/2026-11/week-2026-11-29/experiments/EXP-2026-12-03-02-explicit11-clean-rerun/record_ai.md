# EXP-2026-12-03-02 — AI experiment record

Author: AI agent (Codex). Human companion: [record.md](record.md).

## Authorization and objective

The researcher authorized a fresh rerun of the eleven-class class-only Qwen3-VL experiment after visible ID-prefix leakage was established in experiment 19. The objective is to hold data selection, class balance, model and LoRA recipe fixed while removing the rendered identifier shortcut.

## Required correction

- regenerate every train/dev/test crop from original source imagery and geometry;
- retain cyan target and gray neighbour boxes but render no identifier, text or black banner;
- use one uniform metadata-ID scheme that never enters pixels;
- assert renderer and ID-style independence across labels and splits;
- train from the untouched Qwen3-VL-8B-Instruct base, never the contaminated adapter;
- evaluate source dev and the same 2,872 ten-scene Cartosat GT candidates.

The researcher still permits train/test geographic exposure for a best-number diagnostic. No result is yet claimed.

## Launch status

The read-only plan and geometry pass reproduced 8,273 unique train rows, 982 source-dev rows, 2,872 test rows and the original per-class selection. The new builder regenerates background crops from saved Level-2 source geometry rather than editing contaminated images. Compilation and shell checks passed. Detached session `cartosat_explicit11_clean_build` is rendering the corpus; `cartosat_explicit11_clean_run` waits for the validated READY marker, then performs token/supervision/evaluator checks, a one-step fresh-base smoke test, full one-epoch V0 training, dev evaluation and test evaluation. No metric is yet claimed.

### Validated launch milestone

The build completed and checked 24,254 image references. All classes and splits use the same non-rendered `u...` metadata IDs; no clean render path calls the text/banner overlay. Direct visual checks of annotated and reconstructed-background crops show boxes without the banner. The largest pair is exactly 2,606 tokens under the 3,072 cap. Answer+EOS, evaluator and one-step GPU smoke tests passed. Full fresh-base V0 training is active at 3/1,375 steps; dev and test evaluation remain chained afterward. No final metric is yet claimed.

## Final observed result

The fresh-base run completed at 1,375 optimizer steps. All 982 dev rows and all 2,872 ten-scene GT-box test rows were evaluated, with valid answer tags on every row.

| Cohort | Radar P/R/F1 | Missile P/R/F1 | Binary radar-or-missile P/R/F1 |
|---|---:|---:|---:|
| Dev | .730/.730/.730 | .529/.720/.610 | .708/.835/.766 |
| Test | .214/.214/.214 | .284/.633/.392 | .321/.591/.416 |

Test target counts were 26 TP, 55 FP and 18 FN in the binary radar-or-missile view. This is a successful correction of the experiment-19 leakage collapse, where all 44 targets were rejected and target F1 was zero. Compared with the prior fixed-C1 UP42-matched diagnostic, target precision rose .142→.321 and F1 .242→.416, but target recall fell .818→.591. Missile recall was unchanged at .633 while radar recall fell .571→.214. The remaining problem is radar under-detection plus 55 non-target false accepts, not parser failure or background collapse.

The test score remains exposure-contaminated by the researcher-approved source policy and must not be presented as unseen-site generalization. Primary evidence: `reports/DEV_METRICS.md`, `reports/TEST_METRICS.md`, `eval/{dev,test}_METRICS.json`, and `TRAINING_COMPLETE.json`.

## Radar error analysis

Radar test recall is 3/14. The eleven misses split into military-support-vehicle 6, missile 3, arty 1 and camo 1. The unique training set's 1,000 radar rows contain only one direct Cartosat radar example; the other 999 are external lowres-POC/UP42. Eight misses have a short box side no larger than 18.6 pixels, and failures are scene-correlated. This supports target-domain undercoverage and low-resolution confusability as the primary explanation. Frozen-vision limitations remain a hypothesis pending a controlled arm. See `reports/RADAR_RECALL_DIAGNOSIS.md`.
