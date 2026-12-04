---
id: TASK-67
title: Plot best learned cell coefficients with van Driest comparison
status: Done
assignee:
  - '@codex'
created_date: '2026-10-13 21:46'
updated_date: '2026-10-13 21:46'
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
- [x] #1 Script accepts a run directory and plots the best successful saved applied coefficients on x against cell-center y+ on y.
- [x] #2 Optional --compare-vandriest uses C=kappa*(1-exp(-y+/A+)) at the same centers, default A+=26 and kappa=0.4.
- [x] #3 Command usage is documented and both plot modes are verified on the TASK-40 run.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Reuse the existing validated best-profile loader and saved evaluation arrays; add plotting and parameter flags; document usage; verify both modes and sampled coordinates.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified both CLI modes on task40-local-replay-cells-s1 (PNG with comparison, SVG without). NumPy checks confirmed all 64 coefficients exactly match the saved solver coefficient_field, y+ matches cell centers scaled by fixed u_tau/nu, horizontal/vertical plot data match these arrays, and the comparison matches kappa*(1-exp(-y+/A+)). Visually inspected the comparison plot. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_best_learned_coefficients.py and documented usage. Reads verified best evaluation arrays; plots applied C against cell-center y+ with optional van Driest comparison (A+=26, kappa=0.4), configurable parameters and output. Verified both CLI modes and saved solver values on the TASK-40 run.
<!-- SECTION:FINAL_SUMMARY:END -->
