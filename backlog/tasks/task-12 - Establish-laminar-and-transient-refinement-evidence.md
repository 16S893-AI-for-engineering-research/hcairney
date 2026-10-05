---
id: TASK-12
title: Establish laminar and transient refinement evidence
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-1
dependencies:
  - TASK-11
references:
  - implementation_guide.md
ordinal: 12000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.3; 4.3; 7 Phase 2.

The wall approximation is not expected to reproduce a polynomial to roundoff.

Open decisions / blockers: D4 mesh adequacy and D13 error tolerances are outputs of these studies, not assumed second-order or roundoff claims.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Uniform/stretched refinement compares analytic laminar cell averages and bulk velocity, steady stress and boundaries.
- [ ] #2 Cell-average sine perturbations decay at nu*(pi/(2h))^2 under timestep/mesh refinement.
- [ ] #3 Momentum and energy balance defects separate spatial/temporal effects; measured orders and calibrated provisional tolerances are saved.
<!-- AC:END -->
