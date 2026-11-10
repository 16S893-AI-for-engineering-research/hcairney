---
id: TASK-071
title: Add equal-bin weighting to diagnostic error plots
status: Done
assignee:
  - '@openai'
created_date: '2026-11-09 03:47'
updated_date: '2026-11-09 03:51'
labels: []
dependencies: []
ordinal: 74000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to compare equal-bin profile errors from saved diagnostics without rerunning the solver; current global plots use volume weighting.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Both scripts support --equal-bin with correct arithmetic mean of per-bin absolute errors and clear labeling; defaults remain unchanged.
- [x] #2 Instantaneous --equal-bin and --bins cannot be combined; malformed bin groups fail clearly.
- [x] #3 Focused tests and real diagnostic plotting smoke checks pass without solver runs.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for equal-bin arithmetic, CLI behavior and invalid groups. 2. Extend existing readers and plot labels, keeping defaults and identity checks. 3. Run focused tests and plot both real CSVs into a temporary directory; document usage.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented in original checkout because this is diagnostic plotting, not remaining CMA development. No solver builds, runs, dependency changes, or active-run output changes. Both real CSV plots saved to /tmp/equal-bin-plots.ixWXwD/. Focused suite: 73 passed; git diff --check clean.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added --equal-bin to both diagnostic plotting scripts, calculating mean per-bin absolute error with clear labels and distinct default filenames. Instantaneous --bins is mutually exclusive. Existing defaults preserved; bin validation reused/extended. Updated usage docs. Verified with 73 focused tests and plotting smoke checks on both requested real CSVs.
<!-- SECTION:FINAL_SUMMARY:END -->
