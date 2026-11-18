---
id: TASK-130
title: Report equal-bin endpoint errors in initial comparison
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-18 00:32'
updated_date: '2026-11-18 00:32'
labels: []
dependencies: []
ordinal: 127000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The initial comparison needs terminal error summaries for DSM and Constant Actor, using the existing collection diagnostic error definition and averaging the five completed collection windows equally. Preserve the user-edited velocity limits.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Report each case mean equal-bin absolute error from collection endpoints, excluding warmup and intermediate rows.
- [ ] #2 Average absolute bin errors within each window before averaging windows; do not calculate error after folding the channel or averaging windows.
- [ ] #3 Tests verify reported errors and preserve the current plot limits; run on both requested cases.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Extend the existing endpoint reader to retain validated -bin_absolute_return values alongside velocities.
2. Compute equal-bin error per endpoint before any channel folding, then average endpoints equally and print each case mean and percentage. Document that this follows the CSV reference normalization, independent of plot Uc.
3. Update tests for hand-calculated error means, invalid errors and CLI output; adjust only the stale plot-limit assertion to the user change (ylim 0–0.6).
4. Run the relevant tests and regenerate both real-data figure formats, preserving all current styling and limits.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Baseline: 7 tests pass and one stale layout assertion fails because the user extended velocity ylim from 0.5 to 0.6. Preserve the script limit and update the test. Existing plot_cumulative_error.py defines equal-bin absolute error as the arithmetic mean of -bin_absolute_return.
<!-- SECTION:NOTES:END -->
