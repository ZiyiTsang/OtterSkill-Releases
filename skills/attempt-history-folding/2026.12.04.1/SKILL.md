---
name: attempt-history-folding
description: Preserve long-horizon research history as individually addressable attempt digests with direct links to full records. Use when later attempts need compact access to prior successes and failures under a limited context budget.
version: 2026.12.04.1
metadata:
  "otter.layer": "L3"
  "otter.domains": "research"
  "otter.tags": "context folding, per-attempt digest, evidence retrieval"
  "otter.papers": "Tam et al. (2026), Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents, arXiv:2611.28244v1"
---

# Attempt History Folding（MLEvolver-L3）

## Purpose

Fold each completed attempt into a compact, individually addressable memory entry while keeping its full evidence available for retrieval. This is context management for an ongoing research task; it does not turn an attempt into a reusable technique or change a Skill catalog.

## Trigger

Use when a long-running research task has individually recorded attempts, later attempts need access to earlier results, and the host does not already provide an equivalent per-attempt digest. Keep the operation within the assigned task and its existing research records.

## Inputs

Require the task and attempt IDs, the authoritative Run or Ledger record, its linked Trace or full attempt record, the candidate revision and evaluation status, and the authorized destination for the digest. Read a previous attempt or digest only when needed to describe what changed. If the attempt identity, evidence source, completion status, or write destination is unclear, return the missing item and leave the record untouched.

## Fold one attempt

1. Confirm the Run or Ledger entry and Trace refer to the same task, attempt, and candidate revision. Record the exact evidence references that make the full attempt retrievable.
2. Extract the action taken, observed outcome, supported error or bottleneck, and what changed from the previous context. Separate evaluator results from the agent's explanation. Mark a cause as unknown when the record does not establish it.
3. Write a two-to-four-sentence plain-text digest for this attempt. Keep it specific enough to distinguish this attempt from its neighbors. State when results are pending, incomplete, or inconclusive; do not infer success from plausible code or reasoning.
4. Append the digest and its task ID, attempt ID, candidate revision, Run or Ledger reference, and Trace reference to the existing authorized research record. Preserve one entry per attempt and the original records. If no authorized record destination is available, return the digest with its locators for review instead of creating a new archive.
5. For a later attempt, use the compact entries to identify relevant history, then retrieve the selected full records before relying on details or changing the research direction. Preserve access to successes, failures, and unresolved attempts; do not collapse the history into a rolling summary.

## Output and write boundary

Return or append one digest per completed attempt, with stable identifiers and direct references to its full evidence. Write only to the existing task-local research record or the destination explicitly authorized for this task. Do not create a shared archive, edit the Plan or candidate, delete or replace attempt records, change Agent State or Skills, or decide whether a candidate or method is accepted.

## Limits

A digest is a retrieval aid, not independent evidence that a tactic works or transfers. Open the cited Run, Ledger, or Trace before making a new correctness or performance claim. If the record is missing, stale, or ambiguous, mark the fold unresolved and report the evidence gap.

## Source

[Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents, arXiv:2611.28244v1](https://arxiv.org/abs/2611.28244v1), §3.3 and Figure 14. The paper's folding method condenses each attempt into an individually retrievable digest and expands selected attempts as needed. Figure 14 asks for the action, outcome, root error or bottleneck, and change from prior context in two to four sentences. The paper's benchmark results are specific to its tested agents and tasks; this Skill defines a record-handling operation and makes no performance claim.
