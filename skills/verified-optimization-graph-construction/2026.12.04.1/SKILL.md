---
name: verified-optimization-graph-construction
description: Build an evidence-linked method-transition graph from authorized, stepwise optimization trajectories whose code and evaluation records can be checked. Use for offline construction of reusable transition memory.
version: 2026.12.04.1
metadata:
  "otter.layer": "L3"
  "otter.domains": "research, gpu-kernel"
  "otter.tags": "verified trajectories, method graph, transition examples"
  "otter.papers": "Gong et al. (2025), From Large to Small: Transferring CUDA Optimization Expertise via Reasoning Graph, arXiv:2510.19873"
---

# Verified Optimization Graph Construction（ReGraphT-L3）

Compile authorized, stepwise optimization experience into a directed graph of methods and evidence-linked transitions. The result is a reusable reference artifact; the graph builder does not run the search that later consumes it.

## Inputs

Require the approved trajectory collection, ordered steps with method descriptions and code-revision references, compiler and functional-correctness results for each step, runtime measurements when supplied, workload and hardware identity, the graph’s method-label vocabulary or an approved normalization convention, and an authorized graph destination. A missing check leaves that step unverified.

## Procedure

1. Keep source trajectory IDs, step order, revisions, and evaluator references. Check that each claimed result points to the exact code revision and comparable workload. Do not treat an LLM’s explanation as verification.
2. Label each step with the most specific supported optimization method. Normalize synonymous method names under the supplied vocabulary while retaining the original label and the normalization mapping.
3. Create one node per normalized method and a directed edge for each consecutive method transition in a trajectory. Include the initial state as a source node when the graph schema supports it. Preserve cycles and repeated transitions rather than forcing an acyclic plan.
4. Attach each transition’s concrete example and evidence references to its edge. Mark compile, correctness, and runtime outcomes separately. Include an edge as validated experience only when the required compile and correctness checks passed; keep failed or incomplete transitions in a separate audit list with their status.
5. Summarize graph coverage, unverified steps, and any normalization ambiguity. If an edge has no traceable example or required validation evidence, leave it out of the validated graph and report why.

## Output

Return the graph artifact or a reviewable graph diff: node labels and source aliases, directed edges, attached trajectory and revision references, compile/correctness/performance status, normalization mapping, excluded-step list, and coverage counts. A reader must be able to trace every validated edge to at least one ordered source transition and its evidence.

## Write boundary

Write only to the authorized experience-graph destination. Preserve source trajectories and prior graph snapshots. Do not generate or edit optimization code, rerun an evaluator, infer missing performance results, or update search priorities; those belong to the consuming search workflow.

## Scope

ReGraphT builds a CUDA reasoning graph by normalizing method labels across stepwise optimization trajectories and storing examples on directed method transitions; its later MCGS search uses this graph. This transferable memory representation can organize other stepwise optimization experience only when method labels and validation evidence remain inspectable. The paper’s measured results concern its CUDA benchmarks and models.

## Source

[From Large to Small: Transferring CUDA Optimization Expertise via Reasoning Graph](https://arxiv.org/abs/2510.19873)
