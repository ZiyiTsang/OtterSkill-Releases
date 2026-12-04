---
name: evidence-backed-skill-distillation
description: Draft one scoped candidate rule from an experiment trajectory, preserving its evidence and limits without evaluating, accepting, or publishing the rule.
version: 2026.12.04.1
research_strategy: true
metadata:
  "otter.layer": "L3"
  "otter.domains": "research memory"
  "otter.subtype": "candidate-rule-distillation"
  "otter.tags": "trajectory evidence, scoped rule, boundaries"
  "otter.papers": "daVinci-kernel arXiv:2606.16497"
---

# Evidence-Backed Skill Distillation（daVinci-kernel-L3）

Distill one reusable candidate rule from an observed experiment trajectory. Keep it a proposal whose evidence and scope can be reviewed.

## Inputs, outputs, and write boundary

- Read-only inputs: source trajectory or trace, candidate revision, available success/failure evidence and counterexamples, the original strategy, annotated paper-design/evidence, and the intended task scope.
- Output: one candidate rule with a trigger, action, evidence references, boundaries, and explicitly untested scope.
- Writable state: a new experiment-local proposal file only. Preserve the original strategy, installed guidance, paper annotations, and source evidence unchanged.

## Procedure

1. Read the available trajectory and bind observed outcomes to the candidate revision, workload, and evaluation conditions. If evidence is missing, name the gap instead of inferring it.
2. Separate observed results from explanations. Use failures and counterexamples to limit the rule; do not claim transfer beyond the cases represented by evidence.
3. Draft one rule with: when it applies, what to try, the supporting trace/result references, known counterexamples, and what remains untested. Keep the rule narrow enough to match its evidence.
4. Mark the draft as a candidate and record the original strategy version and annotated paper-design/evidence references.
5. Stop at the proposal. Do not edit or replace active strategy state, evaluate or accept the rule, or publish it.

## Boundaries

Keep the candidate rule separate from the original strategy and paper-design/evidence. A successful trajectory supports a scoped hypothesis; it does not by itself establish general transfer or authorize adoption.

## Example

Trace T shows tactic X followed by a passing result on workload W; draft “For W under condition C, try X,” cite T, and mark other workloads untested.

## Source

[daVinci-kernel](https://arxiv.org/abs/2606.16497) motivates trajectory-based Skill summarization. This skill covers candidate drafting only; the paper's replay, acceptance, and training setup are outside its scope.
