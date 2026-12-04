---
name: playbook-gap-review
description: Review one authorized failure against the accepted playbook and propose narrowly scoped missing advice with trace evidence. Use for proposal-only gap review; this skill does not edit the playbook or evaluation process.
version: 2026.12.04.1
metadata:
  "otter.layer": "L3"
  "otter.domains": "research; playbook maintenance"
  "otter.tags": "ACE; failure evidence; advice proposal"
  "otter.papers": "Zhang et al. (2025), Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models, arXiv:2510.04618"
---

# Playbook Gap Review（ACE-L3）

## Purpose

Review one authorized failure against the accepted playbook and propose missing reusable advice only when the evidence supports a real gap. The playbook owner decides whether to accept a proposal.

## Trigger

Use when the user asks for an evidence-based playbook gap review after a specific failed execution.

## Inputs

Require the task goal, one authorized failure trace or record, evidence tying that failure to the execution, and the current accepted playbook snapshot or version. If the failure record was not supplied or authorized, ask before reading it. Do not rely on an unverified failure label alone.

## Procedure

Inspect the relevant trace events and the playbook guidance that applies to them. Compare the required decision or action with what the playbook says and what the trace shows. Classify the evidence as missing advice, existing advice that was not followed, advice that is ambiguous or conflicting, or insufficient evidence.

Propose a rule only for a demonstrated, reusable gap that the accepted playbook does not already cover. State the condition, the actionable advice, and the trace evidence that supports it. If the guidance already covers the case but was not followed, report that distinction without adding a duplicate rule. If the evidence is insufficient or no gap is demonstrated, return no proposal.

## Output

Return the gap classification, concise evidence references, and either a proposed rule for owner review or a clear statement that no rule is supported. Keep observed facts separate from interpretation.

## Allowed writes

Return analysis and proposals in the response. Write them only to a draft destination the user names or clearly requests. Preserve the accepted playbook and its version exactly. Preserve the existing comparison protocol, success criteria, baselines, and scoring rules exactly.

## Boundary

Do not apply, publish, or version a playbook edit. Do not change how playbooks are compared, evaluated, or accepted, and do not run a follow-up task or benchmark to validate a proposal. Do not introduce a score or outcome claim absent from the supplied evidence.

## Source

This proposal-only ability is informed by [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618), Zhang et al. (2025), especially its reflection and curation of reusable advice. It does not claim to reproduce the paper's update loop or benchmark results.
