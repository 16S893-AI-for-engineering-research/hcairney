---
id: TASK-15
title: Build independent steady quadrature references
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-2
dependencies:
  - TASK-7
  - TASK-1
references:
  - implementation_guide.md
ordinal: 15000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.3; 5.3.

An independent continuum reference must catch PDE errors instead of sharing its implementation.

Open decisions / blockers: D2 reference/high-Re cases and quadrature family/tolerances need a recorded choice; reference implementation may proceed independently of PDE closure code.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Cancellation-resistant root and independent integration produce cell-average velocity, including zero ell and centreline limits.
- [ ] #2 Quadrature refinement and analytic laminar limits establish independent reference error.
- [ ] #3 Reference CLI saves scales, kappa, A_plus, outer model, tolerances and resolution; velocity and optional coefficient diagnostics export separately.
<!-- AC:END -->
