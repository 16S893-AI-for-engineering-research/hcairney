---
id: TASK-34
title: Implement terminal critic regression and deterministic actor updates
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-5
dependencies:
  - TASK-31
  - TASK-33
  - TASK-32
references:
  - implementation_guide.md
ordinal: 34000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.3.

The custom learner should implement only the declared terminal approximation.

Open decisions / blockers: D15 learning rates, update ratio and any critic-only warmup await calibration; clipping, weight decay, scaling or gating require explicit nondefault decisions.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Critic regresses detached stored returns on executed behavior C; actor loss differentiates current mapped C through a critic with frozen parameter gradients.
- [ ] #2 Separate Adam optimizers update only live models with finite loss/gradient checks; behavior snapshots are untouched and version/update counters are distinct.
- [ ] #3 Toy optimum, finite-difference parameter/action gradients and exact-terminal-target tests pass with no bootstrap, target networks, discount recursion or hidden regularization.
<!-- AC:END -->
