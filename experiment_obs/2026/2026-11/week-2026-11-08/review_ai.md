# Weekly review — 8–14 November 2026

Author: Codex. Human companion: [review.md](review.md).

## Completed work

- Audited the historical CoT model against the later class-only model on the same
  fixed radar candidate set and saved instance-level transitions.
- Built and ran a fixed-classifier candidate-gate study over the current detector
  stream with sealed split handling.
- Ran a controlled target-format experiment in which pixels, prompts, LoRA recipe,
  seed and updates were shared; only the supervised output target differed.
- Compared detector-only and several VLM fusion/reclassification policies with
  false positives included.
- Produced a nontrainable hard-negative review manifest and stopped before any
  additional training, as pre-registered.

## Decision carried forward

The class-only output format is the cleaner deployment baseline from the controlled
study. The full-CoT checkpoint remains useful as a paired research artifact and is
preserved for controlled comparison. New retraining should not begin automatically
from the hard-negative ledger; it requires explicit review and scene-isolation
checks first.

Primary evidence remains in the five experiment records under this week's
`experiments/` directory and the original artifacts under
`/sfs/vlm_qwen/experiments/2026-11-11/`.

