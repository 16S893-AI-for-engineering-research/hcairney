---
id: TASK-66
title: Plot the best saved learned velocity profile
status: Done
assignee:
  - '@codex'
created_date: '2026-10-13 21:21'
updated_date: '2026-10-13 21:33'
labels: []
dependencies: []
ordinal: 66000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to view the best evaluated actor in a training run using the same wall-scaled plot as plot_final_profile.py, without rerunning the solver.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script accepts a run directory and plots its best successful selection profile with matching wall scaling and reference options.
- [x] #2 Default and custom figure output work; missing or invalid selection evidence gives a clear error.
- [x] #3 Usage is documented and verified on the TASK-40 example run.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Select the lowest successful E_volume from committed performance events, retaining later ties. 2. Load and verify saved profile data using paths relative to the supplied run directory, then reuse the final-profile figure and options. 3. Document usage and verify selection, wall scaling, errors, and example outputs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reused plot_final_profile.make_figure and all reference/output options. Best successful committed selection is chosen by E_volume with later ties. Saved completion, metadata, and arrays hashes are verified; all paths are resolved relative to the supplied run. Verified 11 plotting tests, including three new tests covering selection, scaling, altered data, CLI formats and missing selection. Generated and visually inspected the TASK-40 example with Re550 reference; selected evaluation 910. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_best_learned_profile.py and documented usage. Verified 11 plotting tests and the TASK-40 evaluation-910 plot with Re550 reference.
<!-- SECTION:FINAL_SUMMARY:END -->
