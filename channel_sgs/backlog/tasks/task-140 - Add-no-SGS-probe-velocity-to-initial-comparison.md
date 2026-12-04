---
id: TASK-140
title: Add no-SGS probe velocity to initial comparison
status: Done
assignee:
  - '@codex'
created_date: '2026-11-20 17:04'
updated_date: '2026-11-20 17:07'
labels: []
dependencies: []
ordinal: 137000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare the existing DSM and constant-actor profiles with the no-SGS run using its five final probe exports; estimate a comparable equal-bin error without collection diagnostics.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Velocity panel includes no-SGS profile averaged equally over channel halves and exports 1600000 through 2000000; scalar panels unchanged.
- [x] #2 Report estimated equal-bin absolute relative error before folding/time averaging, with tests for weighting and missing exports.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Confirm probe format and reference error normalization. 2. Test and implement a no-SGS reader and velocity-only curve with CLI override. 3. Run regression tests and generate the default figure.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified 62 plotting regression tests pass. Generated and visually inspected plots/initial_comparison.png: No SGS appears only in velocity panel. Estimated no-SGS error is 0.02968536933 (2.9685%). Reference is linearly interpolated at probe mean positions; denominator floor 1 matches default runs' reference contract. Tests cover unequal probe counts, pre-fold absolute errors, all five required exports and denominator floor.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added default no-SGS velocity comparison and --nosgs-run override, averaging the five requested exports and both halves equally. Reports estimated original-bin relative error without cancellation. Regenerated comparison PNG; 62 tests pass and git diff --check is clean.
<!-- SECTION:FINAL_SUMMARY:END -->
