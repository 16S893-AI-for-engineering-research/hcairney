---
id: TASK-23
title: Calibrate action bounds and numerical sensitivity
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-3
dependencies:
  - TASK-22
references:
  - implementation_guide.md
ordinal: 23000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.4; 6.1; 7 Phase 6.

An arbitrary coefficient range or insufficiently converged solver can obscure both learning and physical representability.

Open decisions / blockers: D9 C_max and hard-clipped versus alternative action map are unresolved; D13 final solve tolerances/budgets and perturbation sizes require these sweeps.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Regional coefficient perturbations quantify velocity response in wall, buffer, overlap and centreline regions relative to solver/refinement errors.
- [ ] #2 A documented C_max>kappa permits zero and records action-map choice, representability limitations and saturation considerations.
- [ ] #3 Numerical tolerances/budgets are fixed from evidence so meaningful action-induced changes exceed solver noise; target uncertainty and model limits are distinguished.
<!-- AC:END -->
