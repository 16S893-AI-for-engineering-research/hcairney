---
id: TASK-067
title: Support direct-force progression plots
status: Done
assignee:
  - '@pi'
created_date: '2026-11-06 16:16'
updated_date: '2026-11-06 16:20'
labels: []
dependencies: []
ordinal: 70000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The force plotting script only reads PI logs; direct-force runs need acceleration comparison and separate error plots without changing the existing time axes or PI output.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Direct logs produce effective ax, baseline and direct ax together, plus a separate error plot.
- [x] #2 Existing PI plots and time axes, including inspection windows, remain unchanged; tests cover both modes.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Test parsing the actual direct-force key=value log format. 2. Add direct acceleration and relative-error plots using existing time-axis helper and retain PI output. 3. Test direct CLI outputs, inspection windows and parser validation; run regression tests.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Read the solver direct-force key=value format. Direct error uses logged delta_u / reference_u, matching the PI relative-error convention. Direct outputs use force_error and force_accelerations names; PI filenames unchanged. Verification: .venv/bin/python -m pytest tests/test_plot_force_progression.py -q (47 passed); git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added automatic direct-force log parsing, separate relative-error and acceleration-comparison plots, and regression tests. Existing axes, inspection windows and PI outputs preserved. Verified with all 47 plotting tests and git diff --check.
<!-- SECTION:FINAL_SUMMARY:END -->
