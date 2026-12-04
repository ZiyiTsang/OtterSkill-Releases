---
name: trace-trajectory-contrastive-bank-evolution
description: Propose evidence-linked Skill Bank revisions from complete Actor batches by grouping traces under the skills actually selected and contrasting supported outcomes; use for cross-round bank curation.
version: 2026.12.04.1
metadata:
  "otter.layer": "L3"
  "otter.domains": "research"
  "otter.tags": "Skill Bank evolution, selected-skill evidence, success-failure contrast, bank proposals"
  "otter.papers": "TRACE: A Self-Evolving Skill Bank for Consistent, Limit-Aware LLM Agents, arXiv:2608.22793v2"
---

# Trajectory-Contrastive Bank Evolution（TRACE-L3）

## Purpose

Prepare reviewable Skill Bank revision proposals from a complete batch of Actor traces. Use action-time skill selections and supported outcome contrasts to preserve useful entries, refine supported failures, and identify recurring uncovered operations.

## Use when

Use across authorized Skill Bank evolution rounds when an existing frozen bank and complete Actor records are available for the same training unit.

## Inputs and output

Require:

- The frozen bank snapshot, catalog, and content digest seen by each Actor attempt.
- Complete task and attempt identities, public task type when available, actor-visible histories, actual per-turn selected skill IDs, and outcome records from the authorized evolution split.
- The success rule, available tools and capabilities, and references to raw evidence.
- Prior proposals and validation decisions when they are part of this bank's evolution history.

Produce a separate proposal package. Each proposal identifies its mode as rewrite, split, add, unchanged, or unresolved; the replaced entry when applicable; the proposed IDs, descriptions, and self-contained bodies; a concise diagnosis; scope; and evidence references.

## Procedure

1. Reconcile every attempt to its task, bank digest, actor-visible history, action-time selection log, candidate output, and later outcome record. Keep selection records and evaluator feedback separate. Classify infrastructure or scoring failures as unresolved rather than task failures.
2. Group attempts by the skill IDs actually selected before the relevant actions. A trace may appear in more than one selected-skill group. Preserve empty selection, unknown ID, and missing selection evidence as distinct cases.
3. Reconstruct what the Actor could see at decision time from its task, tool results, dialogue history, selected skill bodies, and capabilities. Add evaluator outcomes only to the Curator's evidence view after the attempt is complete.
4. For each selected skill, compare the frozen entry with its linked successful and failed behavior. Treat selection followed by success as correlation, not proof that the selected skill caused the success. Keep entries unchanged when the batch supplies no supported contrast; propose a rewrite or focused split only when the evidence identifies reusable behavior.
5. Examine explicit empty-selection patterns for a reusable operation the bank does not cover. As a conservative engineering threshold for this curation step, require support from at least two distinct tasks before proposing a new entry; the paper's high-level algorithm does not prescribe a numeric threshold. Repeated attempts on one task are insufficient. Keep unknown IDs and missing selection logs unresolved rather than treating them as empty selection.
6. Check each proposal against the frozen bank for duplication, retain uncertainty where the evidence does not establish a fix, and remove instance-specific answers, case names, dates, and record paths from proposed Skill bodies. Keep evidence references in the proposal record.
7. Return the complete proposal package, including unchanged and unresolved groups. The bank owner reviews, validates, and publishes a revision separately.

## Allowed writes

Write only the separate proposal package and its evidence manifest at the supplied training-record location. Keep the accepted bank, catalog, fixed reader, Actor State, selection logs, source traces, scores, and Benchmark package unchanged.

## Boundary

This Skill covers iterative, selection-aware bank curation. It does not bootstrap a bank from an empty state, execute Actor tasks, decide whether a trajectory succeeded, verify candidate Skills on a new test set, publish a bank, select a deployment checkpoint, or use held-out Test results as editing evidence. Follow the owning experiment's split contract; do not report tasks used during evolution as unseen evaluation evidence.

## Source

[TRACE: A Self-Evolving Skill Bank for Consistent, Limit-Aware LLM Agents](https://arxiv.org/abs/2608.22793v2), §2.2 and Algorithm 1, groups trajectories by skills invoked, contrasts their outcomes, proposes refinements or splits, and mines reusable uncovered patterns. The reported CAR-bench evolution uses both public train and test tasks before a separate hidden-set evaluation; this standalone Skill follows the caller's authorized evolution split and keeps any held-out evidence out of bank updates.
