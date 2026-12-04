---
name: skilladam-evolving-issue-ledger
description: Maintain a persistent, evidence-linked ledger of recurring Skill failures and attempted fixes across authorized optimization iterations; use to guide later proposals without editing the Skill.
version: 2026.12.04.1
metadata:
  "otter.layer": "L3"
  "otter.domains": "research"
  "otter.tags": "optimization memory, issue history, failed edits, recurring regression"
  "otter.papers": "SkillAdam: Stable and Efficient Skill Evolution for Agents, arXiv:2609.08944v1"
---

# Evolving Skill Issue Ledger（SkillAdam-L3）

## Purpose

Keep an evidence-linked memory of problems observed during Skill optimization and the outcomes of fixes attempted for them. Carry the ledger into later iterations or a later run only when the task family and evidence scope match.

## Use when

Use when a Skill optimizer needs durable issue history so a later proposal can distinguish a recurring failure from a new one and preserve the outcomes of earlier fixes.

## Inputs and output

Require:

- The prior ledger, or an authorized empty-ledger destination, with its task-family scope.
- Identities or digests for the retained Skill, evaluated candidate, and proposed change.
- Case-linked current and candidate trajectories, evaluator results, and the acceptance decision from the same authorized training iteration.
- References to the original evidence records; retain raw answers and private task material at their existing source.

Update a ledger whose issues contain:

- A stable issue ID, task-family applicability, concise observed pattern, status, and evidence references.
- An attempt history linking each proposed change to the candidate revision, per-case outcomes, acceptance decision, and retained Skill revision.
- The recurrence or resolution evidence that supports the current status.

Return a short next-iteration readout listing unresolved and reopened issues with their evidence references. Separate direct observations from any root-cause hypothesis.

## Procedure

1. Confirm that each current and candidate result refers to the same case, evaluator, scale, and runtime. Keep infrastructure failures, invalid checks, missing evidence, and scored task failures distinct.
2. Describe each observed failure from its evidence before inferring a cause. Match it to an existing issue only when the failure pattern and applicability conditions agree; otherwise assign a new stable issue ID.
3. Record every evaluated fix attempt, including rejected candidates. Link the exact change and its case-level outcomes to the issue it targeted. Mark which Skill revision was retained after the acceptance decision.
4. Reopen an issue when the same supported failure recurs. Mark it resolved only when the supplied results show the failure condition no longer appears within the recorded scope. Preserve earlier outcomes when status changes.
5. Carry the ledger forward only to a comparable task family. Keep differences in evaluator, task scope, or operating conditions explicit; do not generalize a fix beyond the cases represented by evidence.
6. Write the updated ledger at the supplied authorized memory location. If no persistent destination is supplied, return a draft ledger and the missing location instead of creating a new shared memory store.

## Allowed writes

Write only the issue ledger at its supplied project memory destination. Preserve prior attempt records and update status from new evidence. Keep candidate Skill files, accepted Skill content, proposal-generation prompts, acceptance rules, official evaluation records, and raw traces unchanged.

## Boundary

The ledger records what failed and what attempted changes did under their measured conditions. It does not determine the cause of a failure, generate or apply Skill patches, accept a candidate, or use held-out Test feedback to change the learned artifact.

## Source

[SkillAdam: Stable and Efficient Skill Evolution for Agents](https://arxiv.org/abs/2609.08944v1), §4.1–4.2 and Algorithm 1, defines the Evolving Issue Tracker as structured issue and solution-attempt history updated after candidate evaluation, including rejected edits. This Skill externalizes that optimizer memory and does not reproduce the full optimization loop.
