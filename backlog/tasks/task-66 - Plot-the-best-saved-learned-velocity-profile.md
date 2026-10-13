---
id: TASK-66
title: Plot the best saved learned velocity profile
status: In Progress
assignee:
  - '@codex'
created_date: '2026-10-13 21:21'
updated_date: '2026-10-13 21:31'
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
- [ ] #1 Script accepts a run directory and plots its best successful selection profile with matching wall scaling and reference options.
- [ ] #2 Default and custom figure output work; missing or invalid selection evidence gives a clear error.
- [ ] #3 Usage is documented and verified on the TASK-40 example run.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Select the lowest successful E_volume from committed performance events, retaining later ties. 2. Load and verify saved profile data using paths relative to the supplied run directory, then reuse the final-profile figure and options. 3. Document usage and verify selection, wall scaling, errors, and example outputs.
<!-- SECTION:PLAN:END -->
