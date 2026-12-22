# Untested ideas

Author: AI agent (Codex). Human companion: [ideas.md](ideas.md).

No new research proposal was introduced by this setup. Read the human plan and
original project reports for pending questions. Future ideas should name motivating
evidence, an expected test and success criterion; they are proposals until authorized.

## 2026-10-22T15:16:42+05:30 — pending early-prefix visual intervention

The human October22 daily note asks to freeze only early sections, substitute image content, then regenerate Discrimination/Synthesis/Answer. Existing late-answer probing does not do this. Proposed cut points: after Planning+Visual evidence and after Grounding. Use identical-prefix original/new-image controls, verified contrasting donors and free-generation controls; rebuild complete multimodal inputs rather than reusing image-conditioned caches. This is a proposal requiring the user's requested separate go-ahead and GPU availability; not executed. Motivating report: `/sfs/vlm_qwen/experiments/2026-10-21/06_visual_grounding_audit/analysis_40/DEEP_ANALYSIS.md`.

## 2026-10-22T16:42:12+05:30 — ranked weekly proposals

RN-20261022-experiment-priorities: [weekly priority plan](../2026/2026-10/week-2026-10-18/plan_ai.md) maps all ideas in the weekly plan, Paper1 and October21–22 notes. First CPU priorities are label/overlay integrity and visual-claim/analyst-correction review; first proposed GPU experiment is early-prefix continuation. Rejection diagnostics precede new training; concise targets and controlled wording precede token-budget, split-view pipeline, concept-loss and broad checkpoint comparisons. All are proposals; no new execution authorization.

## 2026-10-22T17:22:53+05:30 — early-prefix proposal authorized and started

The user approved the pending cut-point study. Test1-only P1 is now running with fresh L4 baselines and donor verification; no new result is established yet. [Experiment record](../2026/2026-10/week-2026-10-18/experiments/EXP-2026-10-22-07-early-prefix-grounding/record_ai.md).

## 2026-10-22T18:45:06+05:30 — interpret evidence-to-decision baseline before redesign

P1 uses12 recipient proposals from10 scenes, not72 independent examples. Frozen-prefix contradictions test sensitivity, not ordinary-input accuracy or proof that an early description was true. Keep the joint-image model as a comparison baseline; a future direct-answer versus concise checked-evidence+answer comparison on matched valid inputs could separate output-format value from explanation verbosity. Rationale truth and rejection/classification quality need separate evaluation. This is a proposal only, conditional on future approved data and training; no separate-LLM pipeline is presumed better. [Daily discussion](../2026/2026-10/week-2026-10-18/daily/2026-10-22_ai.md).

## 2026-10-22T18:52:45+05:30 — practical next SFT with limited manual review

### Minimal-supervision next-training proposal (not execution)

User lacks capacity to verify five sections per example and asks which text can be shortened. P1 did NOT separately ablate the five sections or measure their classification value; the4/12 versus1/12 result cannot rank section utility.

First proposed next run, once the user supplies the new other/background examples and training is authorized: standard LoRA SFT with class-only targets on reliable four-class labels, preserving the two-view input and a fixed starting checkpoint/adapter recipe. Both question and assistant target should request/contain only the class output; do not retain unverified ground-truth reasoning as an input prefix while calling the task answer-only. This removes any need to author five explanations per example. Keep image preprocessing and vision-encoder policy fixed initially to isolate the output/data question. Do not jump to GRPO or split-model generation based on P1.

Optional compact-evidence arm only where trusted existing text is available: remove Planning and duplicate Synthesis, avoid long forced class-elimination paragraphs, retain a few checked visual observations and at most one context observation when justified; permit unresolved attributes. Target roughly30–60 explanation tokens is a design budget, not a measured optimum. A class-only arm does not teach faithful explanations; compact rationale targets remain a separate capability with their own verification burden.

Compare arms on the same scene-disjoint development examples, including genuine non-target support; report per-class precision/recall, false acceptance, termination, output tokens and latency. Use the same training examples/start/seed/optimization and state whether exposure or compute is matched. Existing R1 is a reference; if the new data changes, an R1-versus-new score cannot isolate shortening as the cause. A same-data comparison requires trusted alternative targets; do not invent five-section negatives to construct a control. Test2 stays report-only and out of iterative tuning.

Output shortening should reduce generation work; training/prefill savings will be smaller because image tokens remain. No performance boost is established until measured. Supporting background: [Lanham et al., Measuring Faithfulness in Chain-of-Thought Reasoning](https://arxiv.org/abs/2307.13702) studies task-dependent CoT influence in language models; it does not validate this VLM or promise shorter targets will perform better.


## Next experiment brief — class-only four-way SFT

Status: dataset-preparation proposal, not authorization to start training. Model remains Qwen3-VL-8B-Instruct with the existing text+merger LoRA recipe and frozen vision blocks; two-view input stays fixed. Train the model to emit only `<answer>CLASS</answer>`; no Planning, Visual evidence, Grounding, Discrimination or Synthesis target is required. This is a classification baseline, not evidence of faithful reasoning.

For each example supply: unique neutral ID; source scene/site ID; close and context images showing the SAME clearly marked candidate; one accepted answer among radar/missile/other/background. Minimal metadata example: `{"id":"sample_001","site":"scene_A","images":["images/sample_001_det.jpg","images/sample_001_ctx.jpg"],"answer":"other"}`. The builder can create the prompt/messages; no manual question or rationale authoring needed. Both views use neutral markings without target-class text. Preserve existing explanations only as optional provenance.

For preparation, distinguish identifiable non-target objects (other) from empty ground/texture/clutter with no identifiable foreground object (background); flag uncertain cases separately instead of forcing a rejection label. Provide reliable unique examples from varied scenes rather than repeated overlapping crops to inflate counts. No mandatory quota was set. Keep source scene IDs so training/development remain disjoint; existing held-out Test1/Test2 sources must not enter training. Next generalization reports require non-target support; positive-only scores cannot assess rejection.

Once data is supplied and training approved, inspect final pixels/prompts as the standing preflight, construct class-only targets and compare the new model against frozen R1 on identical suitable held-out inputs: per-class precision/recall, non-target acceptance rate, output length and latency. Keep Test2 out of iterative selection. Because the data also changes, this comparison does not isolate output shortening as the cause of any gain. No data or model changes were executed for this brief.

Recorded 2026-10-22T19:07:17+05:30; task RN-20261022-next-sft-design.

## 2026-12-22T16:13:00+05:30 — UP42-only radar hard-negative SFT

Task: `up42-radar-next-experiment-20261222`. Status: **proposal only; no execution authorized or launched**. The researcher explicitly scoped this planning task to `/sfs/data/up42_platform_data_02_11` and asked to exclude Cartosat experiments and data.

### Motivating evidence

Train has 25,957 objects in the eight trained parent classes, but only 421 radar (1.62%). A read-only stdlib count of `Train/labels_simple` found those 421 radars distributed across 172 scenes, median two per radar-bearing scene; the largest scene has 25 (5.9% of all Train radar). This supports a stratified scene/site-disjoint development split rather than random object splitting.

Previous UP42 candidate experiments showed the operating-point problem: the selected detector had high radar precision but only about 43–45% recall on the reported clean cohorts, while C1 confirmation generally traded recall for precision. Those historical clean-cohort values are not Test115 scores. Class-only supervision also beat full CoT in the controlled UP42 target-format comparison. Sources: `experiments/2026-11-11/12_candidate_gate_benchmark/reports/CANDIDATE_GATE_RESULTS.md`, `14_fp_aware_fusion/reports/FUSION_RESULTS.md`, and `13_target_format_ablation/reports/TARGET_FORMAT_RESULTS.md`.

### Proposed experiment: UP42-Radar-HN1

**Question:** does replacing generic rejection examples with Train-only mined hard negatives improve radar precision/recall on real candidate boxes, under an otherwise fixed class-only Qwen recipe?

1. **Freeze the data protocol.** Use only `Train/` for training and development. Make an approximately 80/20 scene/site-disjoint development split, stratified by radar count, sensor and GSD, before any augmentation. Keep Test1 and Test2 out of selection. Freeze the SPA→arty mapping before building labels. Use native-pixel geometry consistently; do not mix native and 2× coordinates.
2. **Use rejection labels.** Keep the eight parent classes and add `other` and `background`. `other` covers labelled objects outside the eight classes, including radar-like radomes; `background` is an empty or annotation-free candidate, not an unlabelled object. Review ambiguous backgrounds manually. The saved November evaluation-error ledger remains nontrainable; use it only to define mining categories.
3. **Train two arms with identical positives and optimization.** Arm A uses class-balanced GT/jittered object crops plus generic, reviewed Train backgrounds. Arm B uses the same positives but replaces the generic rejection sample with real Train-only detector false positives and difficult labelled non-radar objects, especially radome, missile, camo and other confusions found only within the training fold. Use close+context views, neutral cyan/gray markings, no rendered IDs or class text, and class-only answer+EOS targets. Keep Qwen3-VL-8B-Instruct, text+merger LoRA, seed, epochs and batch fixed between arms.
4. **Select on development only.** Score exact `p(radar)` rather than relying only on greedy labels. Freeze the detector gate, radar threshold, deduplication and decision rule on the development scenes. Compare both arms with detector-only on identical candidates. Primary metrics are end-to-end radar AP and the full PR curve; also report F1, TP/FP/FN, recall at precision ≥0.85, precision at recall ≥0.60, per-scene results and radar confusion with missile/other/background. GT-box classification is a secondary diagnostic, not the deployment score.
5. **Candidate-ceiling gate.** Measure candidate recall before training. If the candidate generator's development recall is below the desired final recall, improve candidate generation first; no verifier can recover a radar that was never proposed.
6. **Final evaluation only after success.** If Arm B beats Arm A and detector-only on development, retrain the frozen recipe on all 359 Train scenes and score the effective Test115 once with the frozen operating point. Report Test1, Test2 and pooled Test115 separately, with exactly 274 radar GT under the researcher's stated exclusion. Do not choose a threshold on Test1 and then present pooled Test115 as untouched.

A useful initial go/no-go target is **radar recall ≥0.60 at precision ≥0.85 on development**, plus an AP improvement over both controls. This is a target, not a predicted result. If the margin is small, repeat the selected arm with a second seed before final testing. Defer GRPO and broad hyperparameter sweeps until this data-centric comparison establishes a useful SFT baseline.
