---
id: TASK-052
title: Add optional shading and inspection windows to instantaneous error plots
status: Done
assignee:
  - '@openai'
created_date: '2026-11-05 17:50'
updated_date: '2026-11-05 17:54'
labels: []
dependencies: []
references:
  - scripts/plot_instantaneous_error.py
ordinal: 55000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to enable collection highlighting explicitly and inspect a solver-step interval without replacing the full-run plot or resetting elapsed flow-through time.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Collection shading is off by default and enabled with --shading in both plot modes, still limited to training collection rows.
- [x] #2 --inspect-window BEGIN_STEP END_STEP sets exact x limits using recorded times or interpolation between samples, preserves the original time origin, and rejects reversed, equal, or out-of-data bounds.
- [x] #3 Default inspected filenames include the step range and preserve global/bin distinction; --output overrides the default.
- [x] #4 Tests cover both flags, their combination, axis limits and labels, validation, and output naming; documentation includes usage.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Make collection shading opt-in at the CLI and plotting function, preserving metadata eligibility.
2. Test and add step-to-time interpolation for bounded inspection windows; retain full histories and original time origin, clip x limits, and show only window-relevant step ticks.
3. Add range-bearing default filenames, CLI validation and combined-flag tests, and document usage; run the regression suite.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Used test-first checks for opt-in shading and inspection. Kept full history/time origin and y scaling; inspection clips x limits and interpolates unsampled boundary times without extrapolation. Step ticks include the inspection endpoints. Verified real CLI PNG output for both modes, default/custom names, and shading defaults/eligibility. Regression command: .venv/bin/python -m pytest tests/test_plot_instantaneous_error.py tests/test_plot_cumulative_error.py tests/test_plot_probe_profile.py tests/test_plot_pretraining_dataset_distributions.py -q (84 passed). CLI --help and git diff --check also pass.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added opt-in --shading and --inspect-window BEGIN_STEP END_STEP to both instantaneous plot modes. Windows retain run-relative flow times and use range-bearing default filenames; invalid bounds report clear errors. Documented combined usage and verified 84 plotting tests.
<!-- SECTION:FINAL_SUMMARY:END -->
