---
id: TASK-55
title: Extend grouped replay to realization-indexed equilibrium records
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-8
dependencies:
  - TASK-54
references:
  - implementation_guide.md
ordinal: 55000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4; 6.7.

Multiple equilibrium observations share the aggregate return but must not multiply cell or evaluation mass.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 State-only records retain each realization final observation/executed action and the same aggregate cell return; different actions are never averaged into an executed closure.
- [ ] #2 Sampling chooses evaluation, cell under chosen spatial distribution, then realization uniformly, with no extra loss weights; duplication tests preserve total mass.
- [ ] #3 Coordinate-only ensemble compatibility stores one record per cell, not M copies; failed/incomplete ensembles and partial eviction remain forbidden.
<!-- AC:END -->
