# Week of 2026-11-29 — AI state

Author: AI agent (Codex). Human companion: [state.md](state.md).

## 2026-12-02 — Cartosat external GT-box baseline

The fixed `C1_class_only` checkpoint was evaluated without tuning on all 3,933 scored Cartosat v5.1 GT boxes across 15 scenes. Full-cohort radar P/R/F1 is .044/.533/.082 and missile is .082/.629/.146. Precision is poor because 172 non-radar objects were accepted as radar and 245 non-missile objects as missile. Most target objects overlap POC-training footprints; among the cleaner but very small 5-radar/2-missile subset, all were missed. See [EXP-2026-12-02-01](experiments/EXP-2026-12-02-01-cartosat-gtbox-c1/record_ai.md). A later Stage1-box run is not yet performed.
