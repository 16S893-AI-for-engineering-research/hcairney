---
id: TASK-49
title: Execute the unforced 18-configuration study across seeds
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-7
dependencies:
  - TASK-48
references:
  - implementation_guide.md
ordinal: 49000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 7 Phase 9.

The priority experiment asks whether local terminal regression yields useful shared-policy updates under flow dependence.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 All 18 configurations per declared seed run or retain explicit paused/blocked outcomes with matched budgets and complete artifacts.
- [ ] #2 Unperturbed checkpoint selection uses reconverged training-case E_volume and the fixed baseline start; failures cannot yield partial replay or best-policy promotion.
- [ ] #3 Reconverged update-direction diagnostics and all common metrics are recorded at the declared cadence.
<!-- AC:END -->
