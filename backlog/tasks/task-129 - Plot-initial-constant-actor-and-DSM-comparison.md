---
id: TASK-129
title: Plot initial constant actor and DSM comparison
status: Done
assignee:
  - '@pi'
created_date: '2026-11-18 00:15'
updated_date: '2026-11-18 00:21'
labels: []
dependencies: []
ordinal: 126000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare the two Re2000 extended level0 precursor runs using collection-only endpoint means folded across both channel halves. The user confirmed that all velocity curves must share the reference centreline velocity.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script defaults to the requested runs and Re2000 reference, and produces three horizontal panels with the specified labels and velocity limits.
- [x] #2 Velocity comes from collection-diagnostic.csv; coefficient and viscosity use only matching collection endpoints from conditional probes, excluding warmup and averaging both halves.
- [x] #3 Tests cover endpoint selection, averaging, reference normalization and plot layout; script runs on both supplied runs.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read final_endpoint=1 collection rows and use saved mapping volume-mean y coordinates for velocity bins.
2. Read cs2 and musgs files at exactly those endpoint steps; fold symmetric halves equally and average endpoint profiles equally, rejecting missing data or mismatched grids.
3. Normalize velocity by the selected reference centreline, draw three horizontal panels with requested labels and velocity-only limits, and provide run/reference/output options.
4. Add focused tests and run the script against both supplied runs; inspect the exported preview.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented scripts/plot_initial_comparison.py and tests/test_plot_initial_comparison.py. Velocity uses volume-mean mapping positions and CSV endpoint means; scalar quantities use matching cs2/musgs window averages. Endpoints and halves receive equal weight, centreline once. CSV hyphen and underscore names supported. Verified 51 tests across the new script and existing probe plot suites; git diff --check clean. Ran default real-data PNG and PDF exports, each selecting five endpoints (3000000–5000000) and reference Uc=24.289661; visually inspected PNG labels, legends and limits. No solver jobs required.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added the three-panel DSM/constant-actor comparison with shared Re2000 reference-centreline velocity normalization, collection-endpoint-only averaging and symmetric channel folding. Generated plots/initial_comparison.png and .pdf. Verified by 51 passing tests, real-run exports and visual inspection.
<!-- SECTION:FINAL_SUMMARY:END -->
