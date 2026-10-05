---
id: TASK-47
title: Add occasional reconverged actor-update direction diagnostics
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-7
dependencies:
  - TASK-46
references:
  - implementation_guide.md
ordinal: 47000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.5.

Improved critic regression need not predict improved equilibrium velocity.

Open decisions / blockers: Perturbation magnitudes, diagnostic frequency and solve budget allocation require calibration and must be common or explicitly reported across comparisons.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Frozen policies offset positively/negatively along a saved actor-update direction are reconverged with matched case/forcing and controlled initial guesses.
- [ ] #2 Results compare common objective changes against numerical noise and log failed/budgeted diagnostic solves without modifying replay semantics.
- [ ] #3 Diagnostics are optional-frequency checks, not every-update requirements or an exact-local-sensitivity/adjoint acceptance test.
<!-- AC:END -->
