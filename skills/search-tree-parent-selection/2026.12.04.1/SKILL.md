---
name: search-tree-parent-selection
description: Select the next parent and branch from an existing measured kernel search tree using the experiment's declared policy. Use when a completed attempt ledger needs one next parent choice.
version: 2026.12.04.1
metadata:
  "otter.layer": "L2"
  "otter.domains": "research, gpu-kernel"
  "otter.tags": "search tree, parent selection, exploration"
  "otter.papers": "Dong et al. (2025), STARK: Strategic Team of Agents for Refining Kernels, arXiv:2510.16996"
---

# Search-Tree Parent Selection（STARK-L2）

Choose one next parent from an existing kernel search tree. The experiment’s selection policy supplies the tradeoff between strong results and less-explored branches; this Skill does not invent or tune that policy.

## Inputs

Require the tree or attempt ledger with stable candidate and parent IDs, links to each saved revision, compile and correctness status, measured objective values, visit counts, the target workload and evaluator, the declared parent-selection policy, and remaining budget. If the policy or artifact links are missing, request them before choosing.

## Procedure

1. Check that each referenced node resolves to its saved revision and that its evaluation status is explicit. Keep compile failures, correctness failures, incomplete checks, and valid measurements distinguishable.
2. Apply the supplied eligibility and tie rules. Do not rank a candidate by speed when correctness is failed or unverified. A failed node may be selected for repair only when the declared policy permits it.
3. Apply the declared exploration rule to the eligible nodes. If it balances performance and branch coverage, report the evidence for both parts of that choice. Preserve the selected node’s ancestry and any unresolved diagnostic that motivates the next attempt.
4. Return one parent choice and its policy-based reason. If no node is eligible, report the blocking evidence instead of selecting a fallback.

## Output

Return the selected candidate ID and revision, its parent path, the evaluation evidence considered, the policy clause that selected it, and the next branch or repair question. Include a selection timestamp only if the experiment’s existing ledger requires one.

## Write boundary

Return the selection record. Add it to the experiment-local attempt ledger only when that ledger is the authorized destination. Do not edit the candidate, change the selection policy, rewrite prior attempts, run correctness checks, or measure performance.

## Scope

This is the parent-selection step within STARK’s persistent search tree. It can guide a bounded search when an existing tree and policy are available; it does not reproduce STARK’s planning, coding, debugging, dynamic-context, or evaluation agents. Only correctness-passing candidates can contribute valid performance evidence.

## Source

[STARK: Strategic Team of Agents for Refining Kernels](https://arxiv.org/abs/2510.16996)
