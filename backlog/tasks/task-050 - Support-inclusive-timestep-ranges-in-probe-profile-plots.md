---
id: TASK-050
title: Support inclusive timestep ranges in probe profile plots
status: Done
assignee:
  - '@codex'
created_date: '2026-11-05 07:08'
updated_date: '2026-11-05 07:10'
labels: []
dependencies: []
ordinal: 53000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need a representative velocity profile across a chosen sampling window rather than one probe output file.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The --range START END option selects existing probe files inclusively and combines corresponding bins using their sample counts.
- [x] #2 Latest-file and --step behavior remain unchanged; invalid or empty ranges and conflicting selectors report clear errors.
- [x] #3 Range plots identify the selected window, protect input files, and have automated regression coverage and usage documentation.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add regression tests for inclusive file selection and count-weighted averaging by bin identifier.
2. Add mutually exclusive --range/--step selection, range-aware output naming and input protection, and usage text.
3. Run focused numerical and plotting integration tests plus related profile regressions.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented inclusive numeric selection, count-weighted pooling by bin identifier (including bins missing from individual files), range-specific plot titles and filenames, and protection for all selected inputs. Usage and same-bin-definition assumption documented in script help. Verification: 101 tests passed across test_plot_probe_profile.py, test_reference_profile.py, test_plot_cumulative_error.py, and test_plot_instantaneous_error.py; git diff --check passed. Plot tests generated actual PNG and SVG files. Full project suite was not run.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added --range START END to combine existing probe files inclusively with count-weighted bin means. Existing latest/--step behavior is preserved. Verified numerical expectations, selection errors, input protection, and real image output; 101 focused and related regression tests passed.
<!-- SECTION:FINAL_SUMMARY:END -->
