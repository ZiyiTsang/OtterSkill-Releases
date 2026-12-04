---
name: skillopt-epoch-guidance-consolidation
description: Consolidate durable Skill guidance from paired evidence at adjacent epoch boundaries and apply the owner's fixed selection gate; use for the slow-update stage of Skill optimization.
version: 2026.12.04.1
metadata:
  "otter.layer": "L3"
  "otter.domains": "research"
  "otter.tags": "optimizer memory, slow update, epoch comparison, protected guidance"
  "otter.papers": "SkillOpt: Executive Strategy for Self-Evolving Agent Skills, arXiv:2605.23904v2"
---

# Epoch-Wise Guidance Consolidation（SkillOpt-L3）

## Purpose

Summarize durable procedural lessons across adjacent Skill-optimization epochs. Keep the accepted slow guidance in a protected section of the solving Skill and keep optimizer-only meta guidance in its separate private state.

## Use when

Use at an epoch boundary when the same training items have been evaluated under both the previous and current epoch-end Skill, and the run has a fixed selection set for gating a slow update.

## Inputs and output

Require:

- Frozen identities for the previous and current epoch-end Skill.
- Paired task results and traces for the same sampled training items under both Skills, using the same model, harness, tools, and evaluator.
- The current protected slow-guidance section, if any, and the optimizer-side meta note, if the run maintains one.
- The selection set, score rule, and acceptance gate fixed by the owning experiment.

Produce:

- A candidate slow-guidance block with evidence references and explicit applicability conditions.
- A paired comparison record grouping examples as improved, regressed, persistently failing, or stably successful under the supplied metric and success rule.
- A gate record stating whether the candidate block was accepted, rejected, or unresolved.
- An optimizer-side note about helpful, rejected, or persistent edit patterns only when the owner requests that separate artifact; it is never part of the solving Skill.

## Procedure

1. Verify that previous and current results cover the same task items and use the same conditions. Keep mismatched, missing, and unscored items unresolved.
2. Compare paired outcomes using the run's metric and success rule. Record the evidence supporting each category; do not infer a threshold or turn a broken evaluation into a failure.
3. Draft concise guidance only for patterns supported across the paired evidence. State where it applies, what behavior to retain or change, and the references that support the rule. Keep task-specific answers and identifiers in the record rather than in the reusable guidance.
4. Prepare a candidate copy with only the designated slow-update section changed. Return that change as a patch when no candidate destination is authorized.
5. Submit the candidate to the owning workflow's fixed selection gate. Record the result from the same model and harness. Under the SkillOpt gate, a slow update qualifies only if it strictly improves the current score. Record rejected or unresolved proposals with their evidence.
6. Hand accepted guidance to the owning workflow for the next epoch. Keep the optimizer-side meta note separate from the Skill shipped to the solving Agent.

## Allowed writes

Write the comparison, candidate guidance and gate result at the supplied training-record destination. Write a separate candidate copy only when that location is authorized. Keep the retained Skill, selection set, evaluator, held-out Test artifacts, and official results read-only.

## Boundary

This Skill handles the epoch-level consolidation step. It does not run ordinary rollout reflection, merge fast edits, change the learning-rate schedule, choose a best checkpoint, or revise guidance from held-out Test feedback. If no fixed selection evidence is available, return the candidate as unresolved without installing it.

## Source

[SkillOpt: Executive Strategy for Self-Evolving Agent Skills](https://arxiv.org/abs/2605.23904v2), §3.5–3.6 and Algorithm 1, describes a protected epoch-wise slow-update field whose candidate remains subject to the selection gate; optimizer-side meta guidance informs later optimization and is not shipped to the Target Agent. This Skill covers the slow-update slice, not the full SkillOpt optimizer.
