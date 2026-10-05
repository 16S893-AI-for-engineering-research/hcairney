---
id: TASK-24
title: Predeclare physical-fit acceptance criteria
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-3
dependencies:
  - TASK-23
references:
  - implementation_guide.md
ordinal: 24000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 7 Phase 6; 9.

Learning results must not determine their own success thresholds.

Open decisions / blockers: D10/D13 physical thresholds and the definition of meaningful improvement remain open pending evidence; seed counts and study budgets belong to the study-design task.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Whole-profile accuracy/improvement and reliable-convergence criteria are versioned before physical learning, justified by sensitivity, numerical error and target uncertainty.
- [ ] #2 Criteria use common E_volume with secondary spatial/absolute metrics; coefficient recovery and exact local sensitivity are not requirements.
- [ ] #3 Unavailable uncertainty or unresolved accuracy thresholds are explicit blockers, not invented constants.
<!-- AC:END -->
