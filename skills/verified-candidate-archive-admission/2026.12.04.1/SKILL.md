---
name: verified-candidate-archive-admission
description: Admit an already correctness-verified candidate to its experiment-local searchable archive while preserving slower valid stepping stones.
version: 2026.12.04.1
research_strategy: true
metadata:
  "otter.layer": "L2"
  "otter.domains": "candidate archives"
  "otter.subtype": "archive-admission"
  "otter.tags": "correctness evidence, lineage, stepping stones"
  "otter.papers": "CompoundingKernel arXiv:2611.19230v2"
---

# Verified Candidate Archive Admission（CompoundingKernel-L2）

Register an externally verified candidate in the archive for its own experiment. Admission preserves provenance; it does not alter or evaluate the candidate.

## Inputs, outputs, and write boundary

- Read-only inputs: candidate artifact and revision, an existing correctness receipt tied to that artifact, available parent and lineage details, the experiment's archive convention, the original strategy, and annotated paper-design/evidence.
- Output: an admission record that links the artifact, lineage, and correctness evidence.
- Writable state: the experiment-local archive only, using its existing layout or a minimal local index when none exists. Keep the candidate, original strategy, paper annotations, and their evidence unchanged.

## Procedure

1. Confirm the candidate identity and revision match the supplied correctness receipt and that the receipt reports the experiment's required correctness gate as passed.
2. If the receipt is missing, failed, or cannot be tied to the artifact, do not admit the candidate as verified. Return the specific missing or mismatched evidence; do not rerun evaluation.
3. Follow the experiment-local archive convention. If no archive exists, create a minimal searchable index in the experiment only. Include candidate and parent identities, artifact reference, correctness-gate reference, and any objective measurement already supplied, clearly attributed to its source.
4. Retain every correctness-verified candidate, including slower candidates that may serve as stepping stones. Add new records without replacing earlier candidates.
5. Return the archive entry reference and the evidence used for admission. Do not edit code, compute scores, rank candidates, run correctness checks, or measure performance.

## Boundaries

Keep the original strategy and annotated paper-design/evidence read-only. The archive entry is a separate experiment-local state change; preserve the source candidate artifact and point to it or store an immutable copy only as the existing archive convention requires.

## Example

Candidate B has a matching correctness receipt but is slower than candidate A; add B with its parent and receipt, and retain A without rescoring either candidate.

## Source

[CompoundingKernel](https://arxiv.org/abs/2611.19230v2) motivates experiment-local archives of externally verified candidates and retention of slower stepping stones. Its reported results are specific to its benchmark and device.
