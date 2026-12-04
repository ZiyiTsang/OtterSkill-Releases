---
name: falsifiable-hypothesis-design
description: Turn repeated system observations into falsifiable mechanism hypotheses and a minimal discriminating experiment. Use when the cause of a measured behavior is uncertain and experiment design is requested.
version: 2026.12.04.1
metadata:
  "otter.layer": "L2"
  "otter.domains": "research, systems"
  "otter.tags": "hypothesis, controlled experiment, causal diagnosis"
  "otter.papers": "Hamadanian et al. (2025), Glia: A Human-Inspired AI for Automated Systems Design and Optimization, arXiv:2510.27176"
---

# Falsifiable Hypothesis Design（Glia-L2）

Convert a repeatable system observation into competing explanations and an experiment whose outcomes distinguish them. This role produces a test plan; the research workflow owns execution and conclusions.

## Inputs

Require the target and revision, the observed behavior with its run or trace reference, the workload and configuration, the measured signal and evaluator, the editable scope, and the available experiment budget. Use earlier hypotheses or results when the task owner identifies them. If the observation cannot be tied to a reproducible setup, return the missing evidence.

## Procedure

1. Restate the observed signal using its measured direction, units, and scope. Keep raw measurements and trace locations separate from explanations. Note whether the observation repeats under the supplied setup.
2. Name only mechanisms that could explain the signal and are consistent with the supplied evidence. For each, state the evidence that supports it and a plausible alternative explanation.
3. Give each hypothesis a prediction that could be contradicted by an observation. Identify a result that would distinguish it from the alternatives; do not treat a broad goal such as “improve latency” as a hypothesis.
4. Design the smallest controlled experiment that separates those predictions. Specify the control, the single planned change, fixed conditions, measured readout, and any confound that could invalidate interpretation. Reuse the existing evaluator and owner-set acceptance conditions.
5. If no feasible experiment distinguishes the explanations, say which additional observation or control is needed. Return the design without implementing it or claiming a cause.

## Output

Return a compact record with the observation and source, each supported hypothesis and counter-explanation, predicted distinguishing outcomes, and one minimal experiment with its control, change, readout, fixed conditions, and unresolved confounds. Label facts, predictions, and assumptions separately.

## Write boundary

Return the plan in the response. Write it to a task-local draft only when the user names or clearly requests that destination. Do not edit the system, change an accepted research plan, run the experiment, or update persistent guidance.

## Scope

This method extracts Glia’s evidence-based hypothesis and controlled-experiment step. The paper studies LLM-serving system design with an interpretable Researcher and a Supervisor that questions unexplained results. Apply it where repeated workloads expose measurable behavior; a hypothesis remains untested until the owning workflow runs the experiment.

## Source

[Glia: A Human-Inspired AI for Automated Systems Design and Optimization](https://arxiv.org/abs/2510.27176)
