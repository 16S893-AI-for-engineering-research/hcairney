---
id: TASK-67
title: Plot best learned cell coefficients with van Driest comparison
status: In Progress
assignee:
  - '@codex'
created_date: '2026-10-13 21:46'
labels: []
dependencies: []
ordinal: 67000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The saved best actor needs a coefficient plot to compare its wall dependence with the existing van Driest closure, without rerunning training or the solver.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script accepts a run directory and plots the best successful saved applied coefficients on x against cell-center y+ on y.
- [ ] #2 Optional --compare-vandriest uses C=kappa*(1-exp(-y+/A+)) at the same centers, default A+=26 and kappa=0.4.
- [ ] #3 Command usage is documented and both plot modes are verified on the TASK-40 run.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Reuse the existing validated best-profile loader and saved evaluation arrays; add plotting and parameter flags; document usage; verify both modes and sampled coordinates.
<!-- SECTION:PLAN:END -->
