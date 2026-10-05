---
id: TASK-6
title: Verify terminal-loss and physical-action gradients on a toy problem
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-0
dependencies:
  - TASK-4
references:
  - implementation_guide.md
ordinal: 6000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.1–6.3; 7 early gate.

The experiment depends on useful deterministic gradients, not a generic RL implementation.

Open decisions / blockers: D15 toy architecture and tolerances are test settings only; neither these nor toy action bounds choose the physical-study settings.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Analytic terminal regression and a known-optimum toy demonstrate correct loss and action-gradient directions.
- [ ] #2 Finite differences validate actor gradients through a bounded physical action map away from kinks; saturation behavior is explicit.
- [ ] #3 Targets equal detached stored returns; critic parameters freeze during actor differentiation without detaching the action.
<!-- AC:END -->
