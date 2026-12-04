---
name: rubric-calibrated-preference-pairs
description: Select same-prompt preference pairs from responses generated and scored by one checkpoint under a rubric with independent calibration evidence.
version: 2026.12.04.1
metadata:
  "otter.layer": "L1"
  "otter.domains": "posttraining"
  "otter.subtype": "technique"
  "otter.tags": "preference-pairs, rubric-calibration, self-reward"
  "otter.papers": "Self-Rewarding Language Models, arXiv:2401.10020v3"
---

# Rubric-Calibrated Preference Pairs（Self-Rewarding-L1）

## Use when

Use when response quality is preference-based, multiple candidate answers share a prompt, one fixed checkpoint generated and scored them, and the task rubric has independent calibration evidence from the same task type. The rubric and model are inputs to pair selection.

## Select candidate pairs

1. Confirm the prompt IDs, generation-and-judge checkpoint, rubric version, per-response scores, and independent calibration record. Calibration should include close comparisons and examples that can expose fluent but weak answers.
2. Check for uncalibrated slices and visible length or style bias. If the evidence does not support the rubric for a slice, leave that slice unpaired.
3. Within each prompt, select the highest- and lowest-scored responses as a candidate pair. Drop ties. Preserve the responses, scores, rubric, checkpoint, and calibration evidence that justify each selection.

## Output and boundary

Write only the authorized task-local preference-pair selection output: prompt ID, preferred and dispreferred response IDs, their scores, tie status, generation-and-judge checkpoint, rubric version, and calibration reference. Keep the rubric, model weights, training configuration, and held-out evaluator unchanged. The owning workflow performs seed SFT or DPO as applicable and independently evaluates the resulting model and judge agreement.

This trigger requires a calibrated rubric and same-checkpoint generation and scoring. It does not apply to exact-answer tasks, uncalibrated rubrics, cross-checkpoint scoring, or pairs without a shared prompt. A changed rubric, checkpoint, or training objective is a separate experiment rather than an extension of this pair set.

## Source

[Self-Rewarding Language Models, §2.1–§2.4](https://arxiv.org/html/2401.10020v3)
