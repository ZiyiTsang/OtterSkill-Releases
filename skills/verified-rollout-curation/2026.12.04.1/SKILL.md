---
name: verified-rollout-curation
description: Curate task-local outputs sampled from one unchanged policy using an existing per-output verifier and a declared deduplication rule.
version: 2026.12.04.1
metadata:
  "otter.layer": "L1"
  "otter.domains": "posttraining"
  "otter.subtype": "technique"
  "otter.tags": "rollout-curation, verifier, deduplication"
  "otter.papers": "ReST^EM, arXiv:2312.06585v4"
---

# Verified Rollout Curation（ReST-EM-L1）

## Use when

Use when an authorized task pool already has multiple outputs sampled from one fixed policy checkpoint, and an existing per-output verifier can score them. The task prompts may lack reference labels; every selected output still needs recorded verifier feedback.

## Curate the collection

1. Confirm the task IDs, unchanged policy checkpoint, sampling record, verifier and reward version, available budget, and task-local deduplication rule.
2. Apply the same verifier to every candidate output. Preserve each score and checker result with its task and rollout ID. Do not edit the policy or verifier while curating this collection.
3. Apply the declared deduplication rule within each task. Record duplicates, verifier failures, accepted outputs, and tasks with no accepted output. For binary feedback, mark verified successes as accepted examples; retain the raw scores when the feedback is not binary.
4. Summarize accepted-output coverage and the counts removed for verifier failure or duplication.

## Output and boundary

Write only the task-local selection output and its manifest: task and rollout IDs, source checkpoint, verifier version and result, deduplication decision, and accepted-example coverage. The owning workflow decides how to use selected outputs for reward-weighted maximum likelihood or SFT, and performs training and independently held-out evaluation.

This trigger is for curation from an unchanged policy and verifier. If either changed, keep those collections separate. If no per-output verifier or deduplication rule is available, report the missing input and leave selection unresolved. This Skill does not update policy weights or alter the verifier.

## Source

[ReST^EM, §3 and the initialization ablation in §5.3](https://arxiv.org/html/2312.06585v4)
