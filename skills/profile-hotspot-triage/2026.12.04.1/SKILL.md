---
name: profile-hotspot-triage
description: Turn profiler evidence into prioritized, independently actionable optimization targets. Use when a representative workload profile exists; this skill diagnoses targets and leaves implementation to a separately scoped edit.
version: 2026.12.04.1
metadata:
  "otter.layer": "L1"
  "otter.domains": "performance optimization"
  "otter.subtype": "diagnosis"
  "otter.tags": "profiler, hotspot triage, independent edits"
  "otter.papers": "SysLLMatic arXiv:2506.01249v3"
---

# Profile Hotspot Triage（SysLLMatic-L1）

Turn measured profile data into an ordered queue of independently testable edit targets. This is diagnosis only.

## Inputs, outputs, and write boundary

- Read-only inputs: target revision, representative workload, profiler output and source mapping, baseline identity, declared objective/metric, the original strategy, and annotated paper-design/evidence.
- Output: a task-local triage note that gives each hotspot its evidence, uncertainty, and one isolated edit direction.
- Writable state: a new task-local note only. Record the original inputs' paths or revisions and keep them unchanged.

## Procedure

1. Confirm the profile corresponds to the target revision and workload. Mark stale profiles, missing source attribution, and workload gaps.
2. Extract the measured signal and exact source region. Preserve each metric's units and link the raw profile location.
3. Rank hotspots using the experiment's stated objective and the observed profile signal. Do not invent weights or thresholds; if no objective is supplied, order by evidence strength and label the ranking as diagnostic.
4. Separate observation from cause. For each priority, propose one edit direction that can be evaluated on its own. Flag overlapping regions whose effects may not be independent.
5. If the profile cannot attribute a bottleneck reliably, report the missing evidence and stop without guessing.

## Boundaries

Leave code, the original strategy, and annotated paper-design/evidence files unchanged. Do not run an edit or claim an expected gain as a measurement. Keep any proposed change separate from other hotspot proposals so later results remain attributable.

## Example

Repeated samples identify decode_step as a top CPU-time site; rank it first and propose a separate allocation-path edit, marking its effect unmeasured.

## Source

[SysLLMatic](https://arxiv.org/abs/2506.01249v3) motivates profile-based hotspot diagnosis and pattern hypotheses. Its benchmark findings do not establish benefit on another workload.
