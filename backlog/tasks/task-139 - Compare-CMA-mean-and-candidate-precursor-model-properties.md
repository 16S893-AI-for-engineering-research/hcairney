---
id: TASK-139
title: Compare CMA mean and candidate precursor model properties
status: Done
assignee:
  - '@pi'
created_date: '2026-11-19 18:53'
updated_date: '2026-11-19 18:56'
labels: []
dependencies: []
ordinal: 136000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare two fixed-actor precursor evaluations against the same DSM and constant-actor baselines, preserving the existing model-properties analysis and layout.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 New script accepts mean and candidate run directories and produces the four-panel comparison with existing baseline and analysis conventions.
- [x] #2 Mean profiles are solid blue with circles; candidate profiles are dashed blue with circles; candidate histogram is unfilled with blue outline and cross-hatching.
- [x] #3 Tests cover plotting styles, command-line output, and invalid inputs.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse precursor endpoint averaging, histogram pooling, and the shared four-panel layout.
2. Add a two-directory CLI and comparison figure with the requested mean/candidate styles, retaining baseline defaults and output controls.
3. Add focused tests, run related tests, and generate and inspect a plot from the supplied example runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reused the existing endpoint reader and shared layout. Each actor retains its own collection windows and histogram edges. Verified 70 related tests pass. Generated and visually inspected the comparison PNG from the two supplied run directories; mean has 3 completed endpoints and candidate has 4, reported separately by the CLI.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/compare_cma_mean_vs_candidate.py with two positional run directories, baseline overrides, PNG output controls, and requested blue solid/dashed profiles and unfilled cross-hatched candidate histogram. Added focused tests; all 70 related tests pass. Generated and inspected the example comparison PNG in the candidate run directory.
<!-- SECTION:FINAL_SUMMARY:END -->
