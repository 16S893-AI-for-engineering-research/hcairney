---
id: TASK-66
title: Plot the best saved learned velocity profile
status: To Do
assignee: []
created_date: '2026-10-13 21:21'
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
