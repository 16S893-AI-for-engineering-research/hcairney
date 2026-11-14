---
id: TASK-105
title: Skip missing CMA plot data without hiding other failures
status: Done
assignee:
  - '@pi'
created_date: '2026-11-14 02:50'
updated_date: '2026-11-14 02:53'
labels: []
dependencies: []
ordinal: 99000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The CMA analysis wrapper currently stops on partially populated runs. The user wants absent plot inputs skipped, while genuine failures remain fatal.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 All five plotters can be skipped for absent or empty input through the analysis wrapper
- [x] #2 Malformed data and other failures stop the wrapper
- [x] #3 Tests cover skipping and fatal failures
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add an opt-in --skip-missing-data flag to the CMA plotters, using explicit no-data conditions rather than matching general error output.
2. Enable the flag in cma_analysis.sh; retain ordinary fatal exit handling.
3. Test all five plotters on missing and malformed inputs, plus the wrapper and existing plotting tests.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added opt-in --skip-missing-data to plotters and enabled it in the wrapper. Only explicit absent/empty input cases return successfully; malformed input and other errors retain fatal exits. Verification: 19 wrapper/input tests pass; combined plotting regression run has 81 passing tests and one pre-existing failure in test_plot_cma_history.py::test_diagnostic_values_and_shading (also reproduced before changes). bash -n and git diff --check pass.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
CMA analysis now skips plotters with missing data and continues to movies, without hiding other failures. Verified with 19 targeted tests and plotting regression tests; one unrelated baseline plotting assertion remains failing.
<!-- SECTION:FINAL_SUMMARY:END -->
