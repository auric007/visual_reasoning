# Week of 6 December 2026 — AI state

Author: AI agent (Codex). Human companion: [state.md](state.md).

As of 11 December 2026, task RN-20261211-weekly-method-comparison.

Completed comparison: D2 has the best test-tuned end-to-end F1 among completed VLM arms for radar (14.8%) and missile (56.0%); D4 has the best greedy binary F1 (28.0%). D5 training failed on an unreadable image; no final D5 metric exists. No run was resumed.

[Detailed weekly comparison](reports/weekly_vlm_stage2_comparison_2026-12-11_ai.md)
separates v6/v7, GT-box/end-to-end and 16/17-scene evidence; these are selected
research results rather than independent production acceptance scores.
[Today's log](daily/2026-12-11_ai.md) records the review and verification.

Report saved locally. Notebook supervisor was stopped at inspection; GitHub
delivery is not claimed. Original experiment records and researcher notes are retained.

General-methodology follow-up: [ensemble evidence audit](reports/ensemble_evaluation_methodology_2026-12-11_ai.md).
Synthetic examples explain why separate precision/recall scores cannot establish
a combined benefit. Current paired overlap and a realized ensemble result remain
unmeasured in this weekly comparison; no fusion pipeline was built or tuned.
