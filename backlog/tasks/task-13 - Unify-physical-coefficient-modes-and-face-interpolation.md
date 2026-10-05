---
id: TASK-13
title: Unify physical coefficient modes and face interpolation
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-2
dependencies:
  - TASK-12
references:
  - implementation_guide.md
ordinal: 13000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.2; 4.1; 7 Phase 3.

Oracle and learned runs must not use different discrete closure representations.

Open decisions / blockers: D5 recommended location/interpolation and D3 f_outer=1 must be recorded explicitly; D2 kappa=0.4 and A_plus=26 are proposed verification settings to confirm.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Laminar, constant C, prescribed C and explicitly sampled van Driest modes use distance-weighted interpolation of cell C then ell_face=y_face*C_face.
- [ ] #2 Prescribed C persists until replacement; zero recovers laminar and constant/prescribed fields agree.
- [ ] #3 Negative/nonfinite or wrong-size C fails; no hidden damping or clipping is added to learned coefficients and wall ell is geometrically zero.
<!-- AC:END -->
