---
name: candidate-novelty-screening
description: Apply an experiment-supplied novelty rule to one candidate and its comparison set, returning a reasoned accept or reject decision without running a search loop.
version: 2026.12.04.1
research_strategy: true
metadata:
  "otter.layer": "L2"
  "otter.domains": "research search"
  "otter.subtype": "candidate-screening"
  "otter.tags": "novelty, candidate screening, duplicate rejection"
  "otter.papers": "ShinkaEvolve arXiv:2509.19349v1"
---

# Candidate Novelty Screening（ShinkaEvolve-L2）

Decide whether one proposed candidate adds the novelty required by its experiment. This is a single-candidate gate, not a search procedure.

## Inputs, outputs, and write boundary

- Read-only inputs: candidate identity and revision, the experiment's comparison set or archive snapshot, its explicit novelty rule and threshold, the original strategy, and annotated paper-design/evidence.
- Output: an accept or reject decision with the closest comparison, the observed difference, and a concise reason.
- Writable state: a separate experiment-local screening record only. Do not modify the candidate, archive, novelty rule, original strategy, or paper annotations.

## Procedure

1. Bind the candidate and comparison set to the same experiment and record their identities or revisions.
2. Read the experiment's novelty rule and threshold as supplied. If either is missing, ambiguous, or conflicting, return “undetermined” with the missing information; do not invent a setting or import one from the paper.
3. Compare only against the supplied set, using the experiment's stated comparison method. Identify the nearest prior candidate and the concrete, testable difference (or lack of one).
4. Apply the supplied rule exactly and return accept or reject with the evidence for that decision. Novelty is not evidence of correctness or performance.
5. Stop after this candidate. Do not generate candidates, broaden the comparison set, start an iterative search, or add a new novelty service.

## Boundaries

Keep the original strategy and annotated paper-design/evidence read-only and cite their existing references in the screening record. This gate does not edit code, test correctness, score performance, or accept a candidate into the experiment archive.

## Example

The experiment rule requires a distinct testable direction; the candidate repeats an archived transformation without one, so reject it and cite that closest match.

## Source

[ShinkaEvolve](https://arxiv.org/abs/2509.19349v1) motivates candidate-diversity and duplicate filtering. This skill does not import the paper's search loop, thresholds, or optional judge.
