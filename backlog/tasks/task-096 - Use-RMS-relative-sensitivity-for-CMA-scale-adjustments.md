---
id: TASK-096
title: Use RMS-relative sensitivity for CMA scale adjustments
status: Done
assignee:
  - '@pi'
created_date: '2026-11-13 05:49'
updated_date: '2026-11-13 05:57'
labels: []
dependencies: []
ordinal: 93000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Absolute inverse sensitivities saturate all adjustments in the Re550 analysis. Use the measured RMS sensitivity as the reference and interpret the existing floor relative to it. User requests code and tests only, with no analysis rerun or artifact changes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Adjustments use RMS-relative sensitivity and a relative floor, preserve bounds and final normalization, and use unit adjustments for all-zero sensitivity.
- [x] #2 Future outputs identify the revised method and retain the reference and individual sensitivity/adjustment values.
- [x] #3 Focused tests cover the formula, clipping, relative floor, zero sensitivity and analysis output; existing artifacts and unrelated edits remain untouched.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Run existing focused tests and add analytical regression tests for RMS-relative sensitivity. 2. Update calculation, preserve legacy artifact loading while identifying new outputs, and retain reference/coordinate values in numerical metadata. 3. Run focused calculation/workflow/report tests; leave analysis artifacts and existing edits unchanged.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verification: initial baseline command timed out after 120 seconds without reported failures; four analytical regression checks then failed as expected against the old formula. Final focused run: .venv/bin/python -m pytest tests/test_cma_initialization.py tests/test_cma_initialization_workflow.py tests/test_extract_scale_analysis_report.py -q — 45 passed in 247.58 seconds. git diff --check passed. Tests cover RMS reference including zeros, output-unit invariance, relative floor, both adjustment limits, all-zero fallback, saved metadata, legacy loading, normalized output and report compatibility. No analysis rerun or artifact modifications; pre-existing staged documentation/report-script/test edits left untouched. New outputs use a distinct algorithm identifier; historical algorithms remain accepted without reinterpretation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented RMS-relative CMA sensitivity adjustments with the existing floor now relative to the reference, unit fallback for all-zero sensitivity, unchanged final normalization, and saved reference/per-coordinate sensitivity and adjustment metadata. Preserved legacy artifact loading. Verified with 45 focused tests and git diff --check; no analysis rerun or artifact changes.
<!-- SECTION:FINAL_SUMMARY:END -->
