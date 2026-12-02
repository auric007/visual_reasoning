# EXP-2026-12-02-02 — AI experiment record

Author: AI agent (Codex). Human companion: [record.md](record.md).

## Question and protocol

Does `/sfs/data/lowres_poc/cartosat_test/images2x_up42matched` improve fixed-C1 GT-box classification on the intended ten Cartosat scenes? The 2,872 candidates, labels, coordinates, prompt, crop geometry, model and decoding were held fixed; only RGB preprocessing changed.

## Result

| Class | Original P/R/F1 | UP42-matched P/R/F1 |
|---|---|---|
| radar | .054/.500/.098 | .078/.571/.138 |
| missile | .079/.567/.139 | .126/.633/.210 |
| binary radar-or-missile | .093/.727/.165 | .142/.818/.242 |
| other | .995/.856/.920 | .996/.713/.831 |

Binary target counts improved from 32 TP / 312 FP / 12 FN to 36 TP / 217 FP / 8 FN. Other recall declined because many non-targets moved to background. This is a test-selected preprocessing diagnostic, not an untouched final estimate.

Evidence: `/sfs/vlm_qwen/experiments/2026-12-02/18_cartosat_up42matched_c1/reports/FINAL.md`. The run completed 2,872/2,872 rows and its parser, geometry, exact-identity and metric checks passed.
