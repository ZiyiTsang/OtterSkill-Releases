---
name: answer-example-instruction-proposal
description: Generate a single batch of instruction candidates from user-approved input/output demonstrations. Use for example-based instruction drafting; this skill does not score or select candidates.
version: 2026.12.04.1
metadata:
  "otter.layer": "L2"
  "otter.domains": "research; instruction induction"
  "otter.tags": "APE; demonstrations; candidate generation"
  "otter.papers": "Zhou et al. (2022), Large Language Models are Human-Level Prompt Engineers, arXiv:2211.01910"
---

# Answer-Example Instruction Proposal（APE-L2）

## Purpose

Turn approved input/output demonstrations into a batch of candidate instructions. The role ends at proposal generation. The caller owns any later measurement or choice.

## Trigger

Use when the user asks to infer, draft, or diversify instructions from examples of desired behavior. The examples must be supplied by the user or explicitly approved as the source for this task.

## Inputs

Use the requested behavior or task, the approved example pairs, and any stated constraints or output format. If the examples or their authorization are missing, ask for them. Do not treat an evaluation answer, private label, model score, or failed execution as an approved demonstration.

## Procedure

Read the approved pairs as evidence of a shared input-to-output transformation. Identify recurring decisions, constraints, and distinctions that the examples support. Write each candidate as an operational instruction that can guide a future task without copying the example answers.

Make one proposal pass from the approved examples; a second batch requires a separate request. Use the requested batch size when supplied. Otherwise, produce only the distinct approaches the evidence supports and make no claim that the batch size is canonical. Keep differences meaningful and trace each candidate to the demonstrated behavior. Mark ambiguity when the examples support more than one interpretation.

## Output

Return clearly labeled candidate instructions with a brief explanation of which demonstrated pattern each encodes. Preserve the candidate text so the caller can review it.

## Allowed writes

Return proposals in the response. Write them to a file only when the user names or clearly requests a draft destination. Do not update an agent instruction, benchmark, scoreboard, experiment record, accepted skill, or persistent memory.

## Boundary

Do not execute candidates, assign outcome scores, compare measured performance, rank candidates by expected performance, or choose a winner. If the user also requests those steps, state that this role supplies proposals only. Do not present the proposals as guaranteed improvements or as a reproduction of published benchmark results.

## Source

This proposal-only ability is informed by [Large Language Models are Human-Level Prompt Engineers](https://arxiv.org/abs/2211.01910), Zhou et al. (2022), especially its instruction induction from input/output examples. It does not claim to reproduce the paper's evaluation procedure or results.
