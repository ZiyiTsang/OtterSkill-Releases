---
name: quality-diversity-archive-selection
description: Update an experiment's binned or island candidate pool from already evaluated candidates using its declared descriptors and retention rules. Use when archive diversity and parent-pool coverage need an auditable update.
version: 2026.12.04.1
metadata:
  "otter.layer": "L2"
  "otter.domains": "research"
  "otter.tags": "archive selection, MAP-Elites, islands, quality diversity"
  "otter.papers": "Novikov et al. (2025), AlphaEvolve: A coding agent for scientific and algorithmic discovery, arXiv:2506.13131"
---

# Quality-Diversity Archive Selection（AlphaEvolve-L2）

Maintain a diverse pool of evaluated candidates across declared behavior niches or evolutionary islands. This step updates archive membership and records the parent pool; the owning strategy controls candidate generation and evaluation.

## Inputs

Require candidate IDs and immutable artifact references, evaluator outputs and objective directions, correctness or validity status, the archive’s behavior descriptors and binning rule, current bin and island contents, the experiment’s retention and parent-sampling rules, and the authorized write location. If a required descriptor or archive rule is absent, return the missing definition rather than inventing one.

## Procedure

1. Match every candidate’s result to its exact artifact revision. Mark failed, incomplete, or unverified candidates explicitly; only candidates eligible under the experiment’s rule can enter a verified pool.
2. Apply the declared descriptor function and binning rule to eligible candidates. Keep descriptor values, bin identity, objective values, and island identity in the record so each placement can be checked.
3. Apply the archive’s existing within-bin retention rule. Preserve candidates in distinct occupied niches when that rule calls for them; do not collapse candidates merely because they have similar scores. Keep the existing island assignment and migration rule unchanged.
4. Record which entries were added, retained, replaced, or left out, with the rule and evidence for each decision. Preserve the prior archive snapshot or its existing immutable reference.
5. If parent sampling is part of the existing protocol, report the resulting eligible pool and apply its declared sampling rule. Do not infer selection probabilities or tune the exploration-exploitation balance.

## Output

Return the updated archive reference or a reviewable proposed archive diff, with candidate and revision IDs, descriptor and bin, island, validity status, objective evidence, membership decision, and the rule applied. Report pool coverage by occupied bin and island when those dimensions exist in the archive schema.

## Write boundary

Write only to the authorized experiment-local evolutionary archive. Keep source candidates and prior snapshots unchanged. Do not edit descriptors, bin boundaries, evaluator, retention rules, island policy, or parent-sampling weights; changes to those are separate experiment decisions.

## Scope

AlphaEvolve describes an evolutionary database inspired by MAP-Elites and island-based populations to resurface prior ideas while balancing exploration and exploitation. The paper’s public description does not specify every internal archive parameter; use the actual experiment’s declared rules and do not present this procedure as a reproduction of Google DeepMind’s private configuration. The method is useful when candidates have meaningful, evaluable descriptors and the experiment already defines archive policy.

## Source

[AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131)
