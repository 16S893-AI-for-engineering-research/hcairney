---
id: TASK-039
title: Plot instantaneous global absolute error
status: Done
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
- [x] #1 Script plots negative global_absolute_return once per solver step with flow-through time and solver-step horizontal axes.
- [x] #2 Run start uses the first solver_time minus time_since_policy_install; command-line Lx and Ux default to 6.282 and 20.990166.
- [x] #3 Script saves a plot for the supplied precursor CSV and documents usage.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read named CSV fields and retain one global error per solver endpoint. 2. Plot elapsed flow-through times with solver-step labels aligned to actual sampled endpoints, including varying step sizes. 3. Document usage and verify arithmetic and plot generation with sample and supplied data.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified the supplied precursor CSV produces /tmp/precursor-instantaneous-error.png and visually inspected both axes. Synthetic arithmetic checks passed for repeated bins, varying solver intervals and policy-age resets. CLI checks passed for a single sample, custom Lx/Ux, default output, invalid values and input overwrite protection. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_instantaneous_error.py and usage documentation. The plot uses one negative global return per endpoint, elapsed flow-through times from the first installation age, and solver-step labels aligned with sampled times. Verified real CSV plot generation, image appearance, synthetic arithmetic and CLI error handling.
<!-- SECTION:FINAL_SUMMARY:END -->
