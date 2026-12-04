---
id: TASK-042
title: Plot instantaneous absolute error per bin
status: Done
assignee:
  - '@pi'
created_date: '2026-11-02 19:00'
updated_date: '2026-11-02 19:02'
labels: []
dependencies: []
ordinal: 45000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to compare spatial-bin errors over time without changing the existing global-error plotting workflow.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The --bins flag draws one absolute-error trace per spatial bin using coolwarm ordered from lower blue through centerline gray to upper red.
- [x] #2 Without --bins the existing global plot is unchanged; bin plots retain its layout and axes with bin-specific title and ylabel.
- [x] #3 Tests cover bin values, colors, invalid CSV input, and existing global behavior.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for per-bin histories and unchanged global output.
2. Add --bins with ordered coolwarm traces while retaining existing plot formatting.
3. Test invalid bin data, rendered coordinates/colors, and CLI output; run plotting regression tests.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added per-bin reader with finite/nonpositive return checks, duplicate-bin rejection and consistent endpoint-bin checks. Saved ascending bin IDs determine coolwarm positions. Existing global reading and plotting settings are retained. Documented --bins and the shared default output path. Verification: .venv/bin/python -m pytest tests/test_plot_instantaneous_error.py tests/test_plot_cumulative_error.py -q: 24 passed, including CLI PNG exports in both modes and plotted values/colors/axis checks. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added --bins to plot instantaneous absolute error separately for each bin, colored blue/gray/red with coolwarm. Preserved default global plotting and existing layout. Added usage documentation and tests; all 24 plotting tests pass.
<!-- SECTION:FINAL_SUMMARY:END -->
