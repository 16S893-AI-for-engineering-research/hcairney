---
id: TASK-9
title: Add explicit transient advancement and bounded status reporting
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-1
dependencies:
  - TASK-8
references:
  - implementation_guide.md
ordinal: 9000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.2; 7 Phase 2.

Transient integration is a numerical route to equilibrium and a verification capability, never an RL trajectory.

Open decisions / blockers: D6 explicit method and D13 safety factors/step budgets require documented numerical evidence; backward Euler remains the proposed production method.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nonuniform molecular operator and boundary conductances determine tested stable-step limits.
- [ ] #2 Zero, laminar and validated-profile initialization work with advance-to-time, observers and bounded step budgets.
- [ ] #3 Results distinguish achieved time, accepted/rejected steps, invalid inputs and exhausted budgets; nonfinite paths fail outside assertions.
<!-- AC:END -->
