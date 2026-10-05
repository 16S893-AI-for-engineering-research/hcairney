---
id: TASK-29
title: Build one-unforced-solve scripted evaluation lifecycle
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - implementation
milestone: m-4
dependencies:
  - TASK-28
  - TASK-27
  - TASK-21
  - TASK-22
references:
  - implementation_guide.md
ordinal: 29000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4; 6.8; 7 Phase 7a.

The first environment path should prove rewards and reset semantics before any optimizer is connected.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 M=1,f=0 coordinate-only scripted policies run allocate/evaluate/aggregate/finalize with exact metric routing and standalone coefficient-field parity.
- [ ] #2 Every solve uses the saved unforced C=kappa initial profile and resets all fields, forcing, histories and counters; no chained warm starts.
- [ ] #3 Output scheduling leaves returns unchanged within numerical tolerance; target/oracle information is excluded from actor/critic builders.
<!-- AC:END -->
