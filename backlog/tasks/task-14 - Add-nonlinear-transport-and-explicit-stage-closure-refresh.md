---
id: TASK-14
title: Add nonlinear transport and explicit-stage closure refresh
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-2
dependencies:
  - TASK-13
references:
  - implementation_guide.md
ordinal: 14000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.1–4.3.

Nonnegative eddy viscosity alone does not establish explicit stability.

Open decisions / blockers: D6/D13 nonlinear explicit safety margins require tests; state-dependent policy feedback is deferred to the coupled solver task.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Flux includes ell^2*abs(s)*s with finite nonnegative viscosity and discrete dissipative transport for signed shear.
- [ ] #2 Shear/viscosity refresh at each stage; stability controls account for nu+2*ell^2*abs(s), boundary conductances and nonuniform cells.
- [ ] #3 Zero, large and spatially varying C tests validate stability/failure budgets without modifying prescribed actions.
<!-- AC:END -->
