---
name: openskill-independent-verifier
description: Build and run an independently grounded virtual verifier from public development evidence; use for practice feedback on a candidate artifact when target answers and scores are unavailable.
version: 2026.12.04.1
metadata:
  "otter.layer": "L2"
  "otter.domains": "research"
  "otter.tags": "virtual verification, source anchors, deterministic checks, leakage control"
  "otter.papers": "OpenSkill: Open-World Self-Evolution for LLM Agents, arXiv:2606.06741v1"
---

# Independent Virtual Verification（OpenSkill-L2）

## Purpose

Build a narrow practice verifier from public development materials, then run it on a practice artifact. The output is an independent check suite with evidence and coverage; it is not an official task score.

## Use when

Use when an authorized skill-development workflow needs feedback for practice outputs but target answers, hidden tests, or official evaluator results are unavailable to the verifier.

## Inputs and output

Require:

- A public task specification and the allowed development materials for that task.
- Independent, accessible technical sources such as official documentation, repositories, public standards, or published dataset facts.
- A practice environment, runner, and destination for verifier artifacts.
- A practice artifact, supplied only after the verifier checks and their expected results are fixed.

Produce a verification package containing:

- Source anchors with stable IDs, claim, URL, section or location, and the independently derived expected fact.
- Deterministic checks with IDs, requirement, anchor IDs, input, assertion, and pass, fail, unresolved, or unrun status.
- Test source files and the raw execution result when the supplied runner can execute them.
- A coverage report listing supported, failed, unresolved, and untested requirements.

## Procedure

1. Bind the public task specification to its permitted development scope. Form source queries from the domain problem; omit benchmark names, case identifiers, distinctive solution phrases, and other text that could lead to target answers.
2. Find independent sources for verifiable facts, invariants, documented APIs, or output formats. Record the exact source location and how it supports each expected result. Mark claims without independent support as unresolved.
3. Design each check before reading the candidate Skill or practice output. Make assertions deterministic and traceable to an anchor. Do not infer the hidden target rubric from task wording.
4. Freeze the check definitions and expected values, then run them on the supplied practice artifact in the designated environment. Keep the candidate Skill and evaluator feedback outside the verifier author's context until this point.
5. Preserve raw results. Separate an assertion failure from a broken test, an execution error, or an unsupported expectation. Correct a verifier defect only when the source evidence identifies the defect; do not weaken a valid check to obtain a pass.
6. Report exactly which checks ran and what they cover. A passing subset establishes only those checked properties. Return an empty or partial suite with explicit gaps when the available sources do not support a sound verifier.

## Allowed writes

Write only the source-anchor manifest, verifier code or check definitions, raw verifier output, and coverage report under the supplied validation-artifact destination. Keep the candidate Skill, official Benchmark package, scoreboard, and training configuration read-only.

## Boundary

This operation creates and executes virtual checks. It does not create or refine a Skill, access target solutions or scores, modify an official evaluator, select a learned artifact, or claim that virtual success establishes Benchmark success.

## Source

[OpenSkill: Open-World Self-Evolution for LLM Agents](https://arxiv.org/abs/2606.06741v1), §2.2.1–2.2.2 and Appendices B.2–B.3 and F, describes independently retrieved verification anchors and deterministic virtual tests built without target-task supervision. This Skill covers that verifier slice, not OpenSkill's knowledge-acquisition, Skill-evolution, or final-evaluation stages.
