---
id: TASK-138
title: Plot precursor model properties from a supplied run directory
status: Done
assignee:
  - '@pi'
created_date: '2026-11-19 18:02'
updated_date: '2026-11-19 18:06'
labels: []
dependencies: []
ordinal: 135000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare a fixed actor precursor with the same baselines and four-panel layout as the training overall-best PNG, without requiring a training campaign. The example run is not a default input.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 New script accepts a required precursor run directory and writes a four-panel PNG with existing comparisons.
- [x] #2 Velocity and probe profiles average collection endpoints and channel halves equally; histogram pools samples from those same windows.
- [x] #3 Tests cover averaging, pooled counts, missing or inconsistent data, and command-line output.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse collection profile readers and the existing overall-best four-panel layout, with precursor labels.
2. Pool validated coefficient counts for exactly the selected collection endpoints.
3. Add focused tests, run related regressions, and generate an example PNG.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reused read_run_profiles for equal-half/equal-endpoint averaging and extracted a shared static figure builder so training and precursor PNGs retain the same layout. Histograms pool validated counts at exactly the selected endpoint steps; missing or inconsistent data fails explicitly. Verification: 70 tests passed across precursor properties, model animation, initial comparison, and precursor histogram suites. Generated and visually inspected the example run/model_properties.png at 3600x2100 (300 dpi), using 3 endpoints and 326784000 coefficient samples. Unrelated pre-existing animate_cma_training changes were left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_precursor_model_properties.py with a required run-directory argument, default RUN/model_properties.png output, baseline overrides, DPI and histogram cropping. Verified with 70 passing tests and a successful, visually inspected example PNG.
<!-- SECTION:FINAL_SUMMARY:END -->
