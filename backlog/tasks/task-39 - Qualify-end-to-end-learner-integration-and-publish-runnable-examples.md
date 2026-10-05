---
id: TASK-39
title: Qualify end-to-end learner integration and publish runnable examples
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-5
dependencies:
  - TASK-38
references:
  - implementation_guide.md
ordinal: 39000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 7 Phase 8; 8.

Component tests must be joined before spending physical-study budgets.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A one-process smoke run verifies identical-field scripted/learned parity, snapshot isolation, complete replay, terminal updates, failure pause and restart.
- [ ] #2 Clean Debug/Release builds and binding-level invalid-data tests pass; inference, callback, transfer, solver and training timings are reported separately.
- [ ] #3 Tested setup, scripted, train, resume and unperturbed-evaluation examples use real existing fixtures; no absent physical data silently becomes synthetic.
<!-- AC:END -->
