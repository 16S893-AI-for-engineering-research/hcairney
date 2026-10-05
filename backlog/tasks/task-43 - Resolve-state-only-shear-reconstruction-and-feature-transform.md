---
id: TASK-43
title: Resolve state-only shear reconstruction and feature transform
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-7
dependencies:
  - TASK-42
references:
  - implementation_guide.md
ordinal: 43000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.5; 1.4.

The next actor must depend on local flow rather than hide global case information in normalization.

Open decisions / blockers: D8/D18 reconstruction, boundary stencil, transform/scale and range-study settings are unresolved; log1p(chi) is only a candidate.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Finite-volume cell shear reconstruction, boundary treatment and chi=abs(U_y)*y^2/nu are defined and tested on analytic/stretched-grid fixtures.
- [ ] #2 Measured ranges support a frozen local case-independent transform; tests exclude target data, separate coordinates, G, u_tau, h and case-wide statistics from actor inputs/preprocessing.
- [ ] #3 Feature schemas identify a new experiment/fresh compatible replay; critic context remains independently configurable.
<!-- AC:END -->
