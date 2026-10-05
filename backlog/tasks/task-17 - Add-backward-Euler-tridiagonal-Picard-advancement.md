---
id: TASK-17
title: Add backward-Euler tridiagonal Picard advancement
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-2
dependencies:
  - TASK-16
references:
  - implementation_guide.md
ordinal: 17000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.2; 7 Phase 5.

Clustered meshes need efficient production advancement without confusing a linear solve with nonlinear convergence.

Open decisions / blockers: D6 method adoption and D13 Picard tolerance, relaxation, step-growth/retry limits require recorded choices and subsequent calibration.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Backward Euler uses positive lagged face viscosities and iterates to the original nonlinear residual.
- [ ] #2 Iteration limits, rejected steps and bounded retries/step reductions produce meaningful failure statuses.
- [ ] #3 Explicit mode remains available and both methods share geometry, closure, flux and diagnostics.
<!-- AC:END -->
