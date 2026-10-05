---
id: TASK-7
title: Implement half-channel geometry and cell-average state
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-1
dependencies:
  - TASK-3
references:
  - implementation_guide.md
ordinal: 7000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.1; 7 Phase 1.

All fluxes, targets, rewards and volume sampling must use the same cell-average geometry.

Open decisions / blockers: D4 stretching family/parameters and refinement sequences await documented selection; no adequacy is implied by an initial N.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Uniform and smooth wall-clustered meshes have N+1 increasing faces on [0,h], positive widths, centres and distances.
- [ ] #2 Constant-field integration equals h times the value; invalid geometry, mismatched arrays and nonfinite state fail.
- [ ] #3 No periodic coupling exists and documented mesh families support reproducible refinement.
<!-- AC:END -->
