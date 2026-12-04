---
id: TASK-121
title: Support DSM cs2 headers in probe profile plots
status: Done
assignee:
  - '@openai'
created_date: '2026-11-16 19:27'
updated_date: '2026-11-16 19:28'
labels: []
dependencies: []
type: bug
ordinal: 119000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The supplied DSM precursor writes avg(C_SMAG*C_SMAG) in cs2 probe files, while plotting currently requires avg(cs2_applied) and aborts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 DSM cs2 profiles plot for latest, exact-step, and range selections without changing raw values or count weighting.
- [x] #2 Existing applied-cs2 and musgs plotting remains supported, with regression tests.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reproduce the DSM header failure in focused parser and CLI tests. 2. Accept the DSM header as a fallback for applied cs2 in the shared reader and document it. 3. Run probe plotting regressions and plot the supplied DSM files to a temporary output directory.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Baseline: 25 tests passed. Four new DSM cases reproduced missing-header errors before the fix. After the fallback: 43 tests passed across test_plot_probe_profile.py and test_plot_cma_training_probe_profiles.py. The supplied DSM directory produced all three plots using the Re2000 reference in /tmp/dsm-probe-profile-nupc5G. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Accepted the DSM avg(C_SMAG*C_SMAG) column as a fallback for avg(cs2_applied), preserving raw values, count weighting, and existing headers. Added latest/exact/range CLI regression cases and a weighted-value check; 43 tests and real DSM plotting passed.
<!-- SECTION:FINAL_SUMMARY:END -->
