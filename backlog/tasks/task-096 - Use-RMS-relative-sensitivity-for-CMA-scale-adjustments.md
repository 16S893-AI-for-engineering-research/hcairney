---
id: TASK-096
title: Use RMS-relative sensitivity for CMA scale adjustments
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-13 05:49'
updated_date: '2026-11-13 05:49'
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
- [ ] #1 Adjustments use RMS-relative sensitivity and a relative floor, preserve bounds and final normalization, and use unit adjustments for all-zero sensitivity.
- [ ] #2 Future outputs identify the revised method and retain the reference and individual sensitivity/adjustment values.
- [ ] #3 Focused tests cover the formula, clipping, relative floor, zero sensitivity and analysis output; existing artifacts and unrelated edits remain untouched.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Run existing focused tests and add analytical regression tests for RMS-relative sensitivity. 2. Update calculation, preserve legacy artifact loading while identifying new outputs, and retain reference/coordinate values in numerical metadata. 3. Run focused calculation/workflow/report tests; leave analysis artifacts and existing edits unchanged.
<!-- SECTION:PLAN:END -->
