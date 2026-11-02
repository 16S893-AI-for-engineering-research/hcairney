---
id: TASK-039
title: Plot instantaneous global absolute error
status: To Do
assignee: []
created_date: '2026-11-02 07:05'
labels: []
dependencies: []
ordinal: 42000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Inspect instantaneous diagnostic error over a run using elapsed flow-through times alongside solver steps, without counting the repeated per-bin global values more than once.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script plots negative global_absolute_return once per solver step with flow-through time and solver-step horizontal axes.
- [ ] #2 Run start uses the first solver_time minus time_since_policy_install; command-line Lx and Ux default to 6.282 and 20.990166.
- [ ] #3 Script saves a plot for the supplied precursor CSV and documents usage.
<!-- AC:END -->
