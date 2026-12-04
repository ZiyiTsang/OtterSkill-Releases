---
name: workflow-memory-induction
description: Abstract a reusable workflow from an explicitly verified successful trajectory. Use for offline workflow proposals from trace evidence; this skill does not evaluate success or update memory.
version: 2026.12.04.1
metadata:
  "otter.layer": "L3"
  "otter.domains": "research; workflow memory"
  "otter.tags": "AWM; successful trajectory; workflow abstraction"
  "otter.papers": "Wang et al. (2024), Agent Workflow Memory, arXiv:2409.07429"
---

# Workflow Memory Induction（AWM-L3）

## Purpose

Abstract a reusable workflow from a verified successful trajectory. Produce a reviewable memory proposal from the observed work; leave success judgment and memory integration to their authorized owners.

## Trigger

Use when the user asks to turn a successful execution trace into reusable workflow guidance.

## Inputs

Require the task goal, the trajectory or trace, and explicit success evidence tied to that execution, such as an authoritative completion receipt or an existing success decision. Use the accepted workflow memory only when supplied or clearly identified, so the proposal can avoid duplication. If success is not independently established, request the missing evidence or return that no workflow can be proposed yet.

## Procedure

Follow the trace in its recorded order. Extract only actions and decision points that the evidence shows were completed successfully. Separate generalizable subroutines from one-off choices, parameterize instance-specific names, identifiers, paths, and values, and preserve the conditions that make each step applicable.

Represent every proposed workflow with an applicability condition, its parameters, and ordered steps. For each step, state the observed cue, the reasoning supported by the trace, and the action taken. Attach trace locations or event identifiers to material claims. Compare against supplied accepted memory and omit workflows it already covers. If the trace does not establish a reusable sequence, report that it supports no workflow proposal.

## Output

Return workflow proposals for review, or state that the evidence supports none. Distinguish direct trace evidence from any remaining assumption. Do not claim that a workflow is reliable beyond the observed trajectory.

## Allowed writes

Return proposals in the response. Write only to a draft destination the user names or clearly requests. Do not edit accepted memory, a playbook, an agent skill, an agent state, or an experiment record.

## Boundary

Do not run the task again, judge whether the trajectory succeeded, request or use online feedback, score the workflow, or test it on benchmark cases. Treat the supplied verification as a precondition, not a conclusion produced by this role.

## Source

This offline abstraction role is informed by [Agent Workflow Memory](https://arxiv.org/abs/2409.07429), Wang et al. (2024), especially its workflows induced from successful trajectories. It does not claim to reproduce the paper's online learning loop or benchmark results.
