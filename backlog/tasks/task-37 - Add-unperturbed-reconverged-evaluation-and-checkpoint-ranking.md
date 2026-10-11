---
id: TASK-37
title: Add unperturbed reconverged evaluation and checkpoint ranking
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
updated_date: '2026-10-11 18:52'
labels:
  - decision-needed
milestone: m-5
dependencies:
  - TASK-35
references:
  - implementation_guide.md
ordinal: 37000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 6.6; 6.8.

Exploratory behavior reward is not deployed-policy performance and reward scope must not bias checkpoint choice.

Open decisions / blockers: Selection frequency, evaluation solve budget accounting and tie handling must be explicit and common across compared configurations; study counts remain open.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Evaluation freezes an unperturbed actor and reconverges from the saved baseline, reporting E_volume, E_cells, absolute errors, stress, bulk error, saturation and failures.
- [ ] #2 Only valid reconverged E_volume on the training case selects checkpoints, independently of training reward/replay weights; any failure pauses training and rejects promotion.
- [ ] #3 Behavior-flow pointwise base outputs are labeled separately from reconverged evaluation; no held-out dataset enters selection.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Sequencing updated by user approval: TASK-34 -> TASK-36 (loop with provisional settings) -> TASK-35 (calibration and freeze) -> TASK-37. Loop availability remains a transitive dependency.
<!-- SECTION:NOTES:END -->
