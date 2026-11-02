---
id: TASK-039
title: Plot instantaneous global absolute error
status: In Progress
assignee:
  - '@codex'
created_date: '2026-11-02 07:05'
updated_date: '2026-11-02 07:06'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read named CSV fields and retain one global error per solver endpoint. 2. Plot elapsed flow-through times with solver-step labels aligned to actual sampled endpoints, including varying step sizes. 3. Document usage and verify arithmetic and plot generation with sample and supplied data.
<!-- SECTION:PLAN:END -->
