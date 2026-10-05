---
id: TASK-21
title: Implement shared terminal rewards and evaluation metrics
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-3
dependencies:
  - TASK-20
references:
  - implementation_guide.md
ordinal: 21000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.6; 1.4.

Training scope, global weighting and replay sampling must remain independent scientific axes.

Open decisions / blockers: D10 formulas and unit floor are fixed; regularization and reward scaling remain absent initially. Any future change requires a separate experiment, not a hidden setting.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Local returns use -e_i^2 with d_i=max(abs(Utarget_i/u_tau),1); global returns support normalized equal-cell and volume weights.
- [ ] #2 E_volume, E_cells and both absolute wall-unit metrics match hand calculations; global mode routes one shared return to every cell.
- [ ] #3 Error is computed after averaging valid realization profiles, not by averaging individual errors; invalid/incomplete evaluations have no accepted score.
<!-- AC:END -->
