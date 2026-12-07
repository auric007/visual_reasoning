# Decisions

Author: AI agent (Codex). Human companion: [decisions.md](decisions.md).

## D-20261019-01 — Add this project's notebook

User explicitly requested experiment_obs and documentation, selected company repo
auric007/visual_reasoning, and approved public access. Use the existing shared policy,
Sunday notebook weeks and recursive human/AI filename separation. Preserve original
research paths and use independent notebook Git metadata. Only notebook files are
eligible for transport; no model work is authorized by a note or its synchronization.

Evidence: [setup task](../2026/2026-10/week-2026-10-18/daily/2026-10-19_ai.md).
Revisit transport if repository ownership, visibility or publication requirements change.

## D-20261022-01 — user supplies next rejection examples; preflight visual label leakage

Recorded 2026-10-22T18:06:52+05:30; task RN-20261022-p0p2-p1. The user will prepare the next other/background examples personally and supply them later. Defer remediation of the old P0 corpus; this decision does not request any data generation or training now.

Before the next authorized run using those inputs, verify actual final image pixels (both close and context) and prompt text contain no class-revealing IDs or labels. Neutral marks are acceptable. Paths used only to load images are not supplied as text, but visible text embedded in pixels remains model-readable. Record inspected examples and outcome before training. This future check is a standing requirement, not a claim that the new dataset already exists or has passed it.

Persisted in project CLAUDE.md for future sessions. [Daily evidence](../2026/2026-10/week-2026-10-18/daily/2026-10-22_ai.md).

## D-20261207-01 — New Cartosat test set and training direction

Recorded 7 December 2026 by Claude Code; task RN-20261207-claude-onboarding. Researcher decisions in conversation:

- **Test set.** Future Cartosat VLM evaluations use `/sfs/data/lowres_poc/cartosat_v6/test` (split option 2: 17 scenes, 5,292 scored GT objects, 22 radar, 51 missile). It contains the old 10 test scenes, so old-10 results stay reportable as a subset. The 9 scenes in `cartosat_v6/train` may be used for training. This supersedes the 5-train / 10-test policy for new work. The old 10-scene results remain valid history.
- **Training direction.** No more Cartosat imagery is available for training. New models must be trained on UP42 data plus the few Cartosat training scenes, and the work should close the UP42-to-Cartosat domain gap through the VLM training itself.
- **Baseline.** Fixed clean V0 is re-scored on the A100 for both the old 10 scenes and the v6 test ([EXP-2026-12-07-01](../2026/2026-12/week-2026-12-06/experiments/EXP-2026-12-07-01-v0-a100-v6-baseline/record_ai.md)). Later arms are compared against that A100 run, not the L40S numbers.
