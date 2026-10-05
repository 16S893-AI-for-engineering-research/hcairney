---
id: TASK-44
title: Integrate frozen flow-dependent callbacks into nonlinear solves
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-7
dependencies:
  - TASK-43
  - TASK-25
  - TASK-32
references:
  - implementation_guide.md
ordinal: 44000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.3; 4.2; 6.5.

A frozen behavior function is reevaluated as flow changes; holding its first output would implement a different model.

Open decisions / blockers: D18 callback/Picard schedule, under-relaxation, coefficient tolerance and coupled budgets remain open and require recorded tests; no nested fully converged fixed-C default is assumed.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 One batched callback refreshes physical C on a documented coupled policy/velocity schedule with frozen parameters/transforms and inference mode.
- [ ] #2 Accepted equilibrium passes original momentum and profile-change criteria plus actor-recomputed final coefficient consistency; callbacks never reward, train or resample.
- [ ] #3 Coefficient-field and callback modes are mutually exclusive; callback errors preserve failure semantics and cannot accept partial state.
<!-- AC:END -->
