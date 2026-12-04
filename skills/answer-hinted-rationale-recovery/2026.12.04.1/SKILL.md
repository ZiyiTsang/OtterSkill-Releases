---
name: answer-hinted-rationale-recovery
description: Recover a task-local rationale example only after an unaided training attempt fails a trusted answer check and the gold-hint retry can be recorded separately.
version: 2026.12.04.1
metadata:
  "otter.layer": "L1"
  "otter.domains": "posttraining"
  "otter.subtype": "technique"
  "otter.tags": "rationale-recovery, gold-hint, supervised-examples"
  "otter.papers": "STaR, arXiv:2203.14465"
---

# Answer-Hinted Rationale Recovery（STaR-L1）

## Use when

Use for an authorized supervised training example with a trusted target when its unaided attempt fails and a gold-answer hint can recover a useful reasoning example. Keep the unaided attempt and the gold-hinted retry as separate records.

## Recover one example

1. Read the task-local student input, failed unaided attempt, trusted answer, answer checker, and required rationale format. Confirm that the recorded attempt failed the trusted check.
2. Retry rationale generation with the trusted answer as a hint. Record the hint source and the retry attempt so its provenance stays visible.
3. Check the retry's final answer against the trusted answer. When task evidence can be checked, inspect whether the rationale supports its answer rather than copying the hint or citing unsupported evidence. Record any rationale-quality limit that the checker cannot resolve.
4. Form the candidate training example from the clean student input and the checked rationale-answer target. Keep the gold hint out of the student input.

## Output and boundary

Write only the authorized task-local candidate example and its provenance record: task ID, failed unaided attempt, hint source, retry, answer-check result, rationale check, and student input with the hint removed. Leave labels, checkers, model weights, training configuration, and evaluation data unchanged. The owning workflow decides whether to add the example to an SFT set and runs any training and independently held-out evaluation.

This trigger requires a failed attempt, a trusted gold answer, and traceable gold-hint provenance. It does not apply to successful unaided samples, unlabeled failures, or retries whose hint source is unknown.

## Source

[STaR, §3 and Algorithm 1](https://arxiv.org/pdf/2203.14465#page=3)
