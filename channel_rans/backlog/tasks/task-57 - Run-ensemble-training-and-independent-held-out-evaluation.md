---
id: TASK-57
title: Run ensemble training and independent held-out evaluation
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-8
dependencies:
  - TASK-56
references:
  - implementation_guide.md
ordinal: 57000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 7 Phase 9 next study.

The final experiment tests manufactured state variation, not generalization to LES or preservation of unforced physics.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 All declared runs retain complete manifests, matching-forcing baseline comparisons and unperturbed training-ensemble selection history.
- [ ] #2 Selected frozen policies receive the independent held-out final test without tuning; any failed realization has no accepted ensemble score and is explicitly reported.
- [ ] #3 Final-test and unforced diagnostic budgets/results remain separate from training/selection and all starts use the unforced baseline profile.
<!-- AC:END -->
