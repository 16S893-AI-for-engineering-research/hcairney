---
id: TASK-71
title: Compare actor initializations through direct van Driest coefficient fitting
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-15 02:53'
updated_date: '2026-10-15 03:13'
labels:
  - decision-needed
dependencies: []
references:
  - python/channel_rans/models.py
  - python/channel_rans/actions.py
  - python/channel_rans/experiment.py
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User requests a concrete diagnostic plan after similar learned profiles appeared across TASK-40 extended reward/replay variants. Read-only inspection found nearly linear ReLU actors with initially inactive first-layer units, tanh plateaus for log1p(y_plus) inputs, and clipping-related collapse in selected examples. Direct fitting to a known coefficient curve should test whether the actor and optimizer can learn the desired shape without an approximate critic or a flow solve. Van Driest is a proposed diagnostic target, not a claimed exact optimum for the NASA velocity target. Scope is actor-only diagnosis; production defaults, existing runs, and flow-training initialization must remain unchanged unless separately approved. User has requested planning, not implementation. Exact variants, fitting budget, seeds, and error thresholds require agreement. A subsequent coordinate-only critic-direction check needs separate scope; existing TASK-47 covers the later state-only milestone and is not being advanced here.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An agreed benchmark protocol specifies the target curve, coordinates, baseline and initialization variants, controlled settings, seeds, budgets, and coefficient-error thresholds before implementation or execution.
- [ ] #2 Results distinguish fitting raw output from fitting the applied bounded coefficient and report learning curves, near-wall and whole-channel errors, dense-grid checks, inactive ReLU units, tanh saturation, and output clipping for every tested seed.
- [ ] #3 The comparison isolates initialization from input scaling and output-map changes, preserves the constant initial coefficient when comparing hidden initializations, and does not silently change production behavior.
- [ ] #4 The interpretation distinguishes reliable direct-fit success, optimization or clipping failure, and unresolved representation limits; it does not treat either benchmark success as physical validation or benchmark failure as proof of insufficient network capacity.
<!-- AC:END -->
