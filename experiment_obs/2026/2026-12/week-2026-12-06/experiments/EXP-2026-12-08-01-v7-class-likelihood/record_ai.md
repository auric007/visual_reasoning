# EXP-2026-12-08-01 — exact class probabilities on the cartosat_v7 test (V0, D1, D2)

Companion of [record.md](record.md). Author: Claude Code. Task ID: RN-20261207-claude-onboarding.

Status: **running** (launched 8 December 2026, about 19:45 IST). Code: `experiments/2026-12-08/28_v7_class_likelihood/`.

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

## Results

Pending.
