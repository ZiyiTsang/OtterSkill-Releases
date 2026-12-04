---
name: skilladam-volatility-adaptive-edit-budget
description: Convert paired case-level score changes and the prior volatility state into the next bounded Skill-edit budget; use when an optimizer supplies the update parameters and comparable feedback.
version: 2026.12.04.1
metadata:
  "otter.layer": "L2"
  "otter.domains": "research"
  "otter.tags": "edit budget, volatility, paired scores, edit magnitude"
  "otter.papers": "SkillAdam: Stable and Efficient Skill Evolution for Agents, arXiv:2609.08944v1"
---

# Volatility-Adaptive Edit Budget（SkillAdam-L2）

## Purpose

Compute the next Skill-edit budget from variation in paired case-level changes. The result controls edit magnitude; it says nothing about whether a candidate improved.

## Use when

Use after a current Skill and its candidate have both been evaluated on the same training cases, and the optimizer needs the next iteration's fixed edit limit.

## Inputs and output

Require:

- A current-versus-candidate score map keyed by identical case IDs.
- The same scoring rule, model, runtime, and evaluation conditions for both maps.
- The previous volatility value and the run's beta2, base budget, minimum budget, variance cap, integer-rounding rule, and budget unit.
- A declared score normalization to a common scale before calculating variance.

Return a budget-update record containing the paired case references, normalized deltas, variance estimate, prior and updated volatility, parameters, rounding rule, budget unit, and next budget.

## Procedure

1. Validate the pairings. If a case is missing from either side, conditions changed, or the scores are not comparable, return an unresolved update and name the gap.
2. For each paired case i, calculate delta_i as candidate score minus current Skill score after applying the declared normalization.
3. Calculate the variance of the deltas using the estimator declared by the run. Under the Penguin SkillAdam training contract, use sample variance with denominator n minus one and use zero when fewer than two paired cases are available.
4. Update volatility as V_t = beta2 × V_previous + (1 − beta2) × variance_t.
5. Calculate the next budget as max(minimum budget, integerize(base budget × (1 − clip(V_t / variance cap, 0, 1)))). Use the integer-rounding rule fixed by the owning method before training; the current Penguin SkillAdam adapter uses round and counts unified-diff hunks.
6. Return the complete calculation and the exact state to carry into the next update. Keep the acceptance decision separate: a low-variance regression is still a regression.

## Boundary

This operation updates volatility and recommends an edit-size limit only. It does not propose edits, run evaluations, decide acceptance, or select the final Skill. If one paired case is available, report that the variance estimate has no across-case information even though the run's declared single-case convention may return zero.

Return the calculation to the owning optimizer. Write the calculation only to an authorized iteration record when a destination was supplied. Keep the optimizer state and the Skill source under the owning workflow.

## Source

[SkillAdam: Stable and Efficient Skill Evolution for Agents](https://arxiv.org/abs/2609.08944v1), §4.1–4.2 and Algorithm 1, derives the volatility-controlled update magnitude from paired case-level improvements. Parameter values and the integer budget unit belong to the owning experiment; this Skill does not treat the paper's optimizer settings as universal defaults.
