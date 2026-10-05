---
id: TASK-8
title: Implement molecular flux and discrete balance diagnostics
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - implementation
milestone: m-1
dependencies:
  - TASK-7
references:
  - implementation_guide.md
ordinal: 8000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.1; 4.1; 4.3.

The laminar operator establishes signs and conservation used unchanged by turbulent and forced paths.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Interior molecular gradients, positive G source, wall flux nu*U0/y0 and exactly zero centreline flux obey the half-channel sign convention.
- [ ] #2 Volume-weighted RHS telescopes to Gh minus wall flux; discrete energy diagnostics separate source work and dissipation.
- [ ] #3 Stress, bulk velocity and dimensionless residual diagnostics have explicit cell/face locations.
<!-- AC:END -->
