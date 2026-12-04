---
name: partial-trace-step-value-labeling
description: Label partial states in a validated ReST-MCTS* search tree with the run's reachability and distance rule; use when preparing process-reward labels, leaving search and model training to the method owner.
version: 2026.12.04.1
metadata:
  "otter.layer": "L1"
  "otter.domains": "posttraining"
  "otter.subtype": "technique"
  "otter.tags": "process-reward, search-trees, step-value-labels"
  "otter.papers": "ReST-MCTS*, arXiv:2406.03816v3"
---

# Partial-Trace Step-Value Labeling（ReST-MCTS-L1）

## Use when

Use when the ReST-MCTS* workflow supplies a validated search tree and verifier outcomes, and needs evidence-grounded values for its partial states or steps. The method owner supplies the labeling rule and destination schema.

## Inputs

Collect the task and training-split identity; the immutable search tree with stable node IDs, parent links, partial states and actions; verifier records for terminal outcomes; the run's step-value rule, including how it uses reachability and distance to verified-correct outcomes; and the required output schema and destination.

Use authorized training evidence only. Preserve incomplete, missing or conflicting verifier outcomes as unknown. When the tree, terminal evidence or value rule is incomplete, identify the gap and request the missing source from the run owner before assigning values. Do not invent a score mapping, cutoff or distance convention.

## Label the tree

1. Check that node IDs are unique, each non-root node has a valid parent, the parent links form a tree, and every terminal node has an outcome record for the same task and tree. Record malformed or unmatched records as unresolved; do not repair source traces.
2. For each partial state or step in scope, trace its descendants to verifier-confirmed terminal outcomes. Compute reachability and distance using the supplied rule. Apply its value mapping exactly; do not infer success from plausible text or treat an incomplete run as a failure.
3. Emit one record per labeled node in the required schema. Include the task and tree IDs, node and parent IDs, step identity, assigned value, reachability and distance evidence required by the schema, the verifier evidence reference, and the rule version. Account for every in-scope node as labeled or unresolved with a reason.
4. Cross-check every value against its evidence path and rule. Return the labels with a manifest of the source tree identities, rule version, and labeled, unresolved and skipped records.

## Boundary

Write only the requested step-value label records and their manifest in the supplied output location. Keep source trees and verifier records read-only. Search-tree construction and selection, rollout budgets, process-reward-model design or training, policy training, Benchmark execution and runtime setup stay with the ReST-MCTS* method owner and the normal host workflows.

## Source

[ReST-MCTS*, §3.1–§3.2 and Algorithm 1](https://arxiv.org/html/2406.03816v3)
