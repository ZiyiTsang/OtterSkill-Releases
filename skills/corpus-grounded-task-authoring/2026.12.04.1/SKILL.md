---
name: corpus-grounded-task-authoring
description: Author self-contained SPICE training tasks and source-grounded verifiers with separate Challenger and Reasoner data views; use for task construction, leaving blind difficulty screening and model training to the SPICE workflow.
version: 2026.12.04.1
metadata:
  "otter.layer": "L1"
  "otter.domains": "posttraining"
  "otter.subtype": "technique"
  "otter.tags": "corpus-grounding, task-authoring, data-view-isolation"
  "otter.papers": "SPICE, arXiv:2510.24684v1"
---

# Corpus-Grounded Task Authoring（SPICE-L1）

## Use when

Use when an authorized training corpus must be turned into source-grounded, self-contained questions with checkable answers for the SPICE workflow. This Skill owns task authoring, the answer verifier and role-specific data views.

## Inputs

Resolve the authorized corpus and its revision, the training objective or failure slice, the permitted source material, the solver-facing task format, the answer-equivalence rule or verifier requirements, the required case schema and the output location. Keep corpus provenance stable enough to locate the supporting passage again.

If the allowed source, solver view or answer-checking rule is unclear, ask the task owner to resolve it before authoring. Do not fetch unapproved material or fill evidence gaps with model guesses.

## Author and verify each task

1. Choose a source passage that supports a useful training question and a defensible expected answer. Record the corpus ID, revision and passage locator outside the solver-facing task.
2. Write a clear question whose required facts are available in the task the Reasoner will receive. Do not require the Reasoner to access the source document. Keep the task statement free of the expected answer, verifier, and source material that the Reasoner is not permitted to see.
3. Write the reference answer and an answer-equivalence rule or verifier grounded in that passage. Check that the passage entails the target, the question has a determinate answer under its stated information, and the verifier accepts the reference answer. If the source cannot support a checkable target, leave the task out and record the gap.
4. Preserve the data-view boundary in the case record: the Challenger may receive the authorized source; the Reasoner receives only the self-contained statement; the evaluator receives the statement, reference answer, verifier and provenance needed to score it. Use the host's case format when supplied, with hidden fields kept out of the Reasoner view.
5. Return one record per usable task containing its solver-facing statement, reference answer, verifier or equivalence rule, source provenance, and view assignment. Make every field traceable to its source or case requirement.

## Boundary

Write only the authorized task, answer, verifier and provenance records at the supplied destination. Keep the source corpus and existing Benchmark packages read-only. Blind Reasoner attempts, difficulty screening from mixed success, Challenger and Reasoner rewards, role-specific DrGRPO advantages, shared-policy updates, sampling schedules and training infrastructure belong to the SPICE method owner and normal host workflows; this Skill does not run them.

## Source

[SPICE, §2.2–§2.5 and Algorithm 1](https://arxiv.org/html/2510.24684v1)
