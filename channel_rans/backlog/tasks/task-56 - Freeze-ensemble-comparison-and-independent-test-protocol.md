---
id: TASK-56
title: Freeze ensemble comparison and independent-test protocol
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-8
dependencies:
  - TASK-55
  - TASK-50
references:
  - implementation_guide.md
ordinal: 56000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 7 Phase 9 next study.

The ensemble stage must retain comparability while keeping the final test independent.

Open decisions / blockers: D15 ensemble-study budget/seed counts/frequency and D16 any evidence-based pruning remain explicit decisions; held-out results cannot tune them.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Initially all 18 configurations per seed are specified; any reduction links an approved unforced-evidence decision rather than silently dropping axes.
- [ ] #2 Common seeds/budgets/settings/frequency and selection by training-ensemble unperturbed E_volume are fixed; held-out forcing is used only after checkpoint selection.
- [ ] #3 Corresponding forced C=kappa baselines and the physical-target ensemble-mean objective are specified; unforced performance is diagnostic only.
<!-- AC:END -->
