---
name: instance-pareto-candidate-selection
description: Choose a prompt candidate to evolve from a fixed per-instance score matrix using GEPA's best-per-instance frontier and frequency-weighted sampling. Use when comparable candidate scores are complete for a reserved selection set.
version: 2026.12.04.1
metadata:
  "otter.layer": "L2"
  "otter.domains": "research"
  "otter.tags": "prompt optimization, instance-wise leaders, Pareto, frequency sampling"
  "otter.papers": "Agrawal et al. (2025), GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning, arXiv:2507.19457"
---

# Instance-Pareto Candidate Selection（GEPA-L2）

Select one existing candidate for the next mutation from its scores on a fixed set of task instances. Follow GEPA’s instance-wise frontier and the pruning order of the experiment's pinned selector.

## Inputs

Require stable candidate IDs, a complete candidate-by-instance score matrix on the same reserved selection set, the metric definition and direction, the selection-set reference, and the experiment’s aggregate pruning scores and tie order. Scores must be comparable across candidates on each instance. Surface missing scores or a missing pruning policy before making a selection.

## Procedure

1. Confirm the matrix uses one metric with a declared direction and that every candidate was evaluated on the same instances. Preserve raw scores and their source. For a lower-is-better metric, use its declared comparable ordering without rewriting the saved values.
2. For each instance, find the best score and retain every candidate tied at that score in that instance’s leader set. Collapse only repeated references to the same candidate ID; do not break score ties arbitrarily.
3. Form the candidate set from the union of all instance leader sets. Visit candidates in the declared pruning order. In the linked GEPA implementation this is ascending aggregate score with ties in input order. Remove a candidate only if every instance it leads still has another retained leader. Decrement the leader counts immediately after each removal.
4. Remove pruned candidates from the leader sets. For each remaining candidate, count the instances on which it remains a leader. Sample one candidate with probability proportional to that count; report the counts and the resulting probability for every eligible candidate.
5. If the retained set is empty or all weights are zero, return the inconsistency and do not fall back to the globally highest average. Otherwise return the sampled candidate for the caller’s next evolution step.

## Output

Return the selected candidate ID, its artifact/version reference, the fixed selection-set and metric references, the pruning order and removals, the original and remaining instance-leader sets, final frequency counts, sampling probabilities, and the random draw or selection record required by the experiment ledger.

## Write boundary

Return a selection record. Write it to the authorized task-local candidate ledger only when that destination is specified. Do not edit prompts, add scores, change metric direction, evaluate candidates, mutate the candidate pool, or replace the reserved selection set.

## Scope

GEPA separates rollout-feedback data used to propose prompt updates from a reserved per-instance set used to select candidates. Algorithm 2 builds the instance leader sets and samples by the remaining leader frequency after pruning. The linked implementation defines the pruning policy used here. Keep final held-out validation under the owning workflow.

## Source

[GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning, §3.1 and Algorithm 2](https://arxiv.org/html/2507.19457). [GEPA reference implementation](https://github.com/gepa-ai/gepa/blob/ce5b0d6e3d6af6c6dbec6de2c54536bbb961d309/src/gepa/gepa_utils.py).
