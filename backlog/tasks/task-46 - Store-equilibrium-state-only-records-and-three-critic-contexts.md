---
id: TASK-46
title: Store equilibrium state-only records and three critic contexts
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-7
dependencies:
  - TASK-45
  - TASK-33
references:
  - implementation_guide.md
ordinal: 46000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 6.4–6.5; 6.7.

Final local state/action records are an intentional approximation, not transitions or exact sensitivities.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Final actor observations/actions are recomputed consistently on accepted equilibria; base/behavior comparisons use identical behavior-flow observations.
- [ ] #2 Q(chi,C), Q(y/h,C) and Q(chi,y/h,C) have distinct schemas and tests; critic does not automatically receive post-solve velocity profiles.
- [ ] #3 Incomplete/failed equilibria are ineligible; old coordinate replay cannot enter these experiments and actor updates keep stored observations fixed.
<!-- AC:END -->
