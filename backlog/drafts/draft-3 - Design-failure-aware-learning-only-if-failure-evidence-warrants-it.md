---
id: DRAFT-3
title: Design failure-aware learning only if failure evidence warrants it
status: Draft
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - deferred
  - decision
milestone: m-9
dependencies:
  - TASK-50
references:
  - implementation_guide.md
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.8.

Initial pause/exclusion means the critic has not learned failure avoidance; penalty logging alone does not fix that.

Open decisions / blockers: Failure penalties, recovery/backoff, minimum successes and feasibility surrogate are all deferred and require a separate approved experiment.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Evidence motivates any departure from full-ensemble admission and documents why conservative exploration is insufficient.
- [ ] #2 Any proposed minimum-success/penalty policy specifies S=0, budget/promotion semantics and the limits of finite penalties for unbounded errors.
- [ ] #3 Coordinate finite pre-solve records and state-dependent unavailable equilibria are distinguished; arbitrary last iterates never become invented equilibrium records.
<!-- AC:END -->
