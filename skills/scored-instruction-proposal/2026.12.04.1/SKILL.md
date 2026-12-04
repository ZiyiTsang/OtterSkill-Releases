---
name: scored-instruction-proposal
description: Read a frozen history of instructions and their scores to propose the next instruction candidates. Use when proposal generation is requested; this skill does not execute, score, select, or publish candidates.
version: 2026.12.04.1
metadata:
  "otter.layer": "L2"
  "otter.domains": "research; instruction optimization"
  "otter.tags": "OPRO; frozen history; candidate generation"
  "otter.papers": "Yang et al. (2023), Large Language Models as Optimizers, arXiv:2309.03409"
---

# Scored Instruction Proposal（OPRO-L2）

## Purpose

Use a fixed record of prior instructions and their scores to draft the next instruction candidates. The role ends with proposals; the caller owns execution, measurement, selection, and any state change.

## Trigger

Use when the user asks for next-candidate instructions based on an existing scored history. This is not a prompt for running an optimization loop.

## Inputs

Require the task objective, a frozen set of instruction-and-score records, the meaning and direction of the score, and any applicable constraints. Use additional task statements or examples only when the user supplies or authorizes them. If the score direction is unclear, records mix incompatible objectives, or the history is still changing, ask for a stable, comparable input set before proposing.

## Procedure

Treat the supplied history as immutable evidence. Preserve its score meanings; do not recalculate, normalize, or infer missing scores. Look for patterns associated with stronger and weaker records, then propose instructions that address the objective while differing in a meaningful way from the recorded candidates. Avoid copying target answers or overfitting to isolated examples. Cite the record identifiers that motivated each proposal, and mark any rationale that is uncertain.

Use the requested candidate count when supplied. Otherwise, return only candidates with distinct, evidence-based approaches; do not imply a canonical count. Make one proposal pass from the frozen input. A new history snapshot or another proposal pass requires a separate request.

## Output

Return each candidate instruction with a concise rationale and the relevant history identifiers. Keep proposal text separate from commentary so the caller can use it without editing.

## Allowed writes

Return the proposals in the response. Write a draft only to a destination the user names or clearly requests. Do not change the frozen history, agent state, playbook, benchmark, scoreboard, experiment record, or accepted instruction.

## Boundary

Do not execute candidates, run an evaluator, assign or predict scores, rank proposals as measured winners, change the objective or scoring process, or publish a candidate. If requested, explain that this role ends before those steps.

## Source

This proposal-only ability is informed by [Large Language Models as Optimizers](https://arxiv.org/abs/2309.03409), Yang et al. (2023), especially the optimizer's use of previously scored instructions to generate new candidates. It does not claim to reproduce the paper's measurement or selection procedure or results.
