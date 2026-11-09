---
id: TASK-071
title: Add equal-bin weighting to diagnostic error plots
status: To Do
assignee: []
created_date: '2026-11-09 03:47'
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
- [ ] #1 Both scripts support --equal-bin with correct arithmetic mean of per-bin absolute errors and clear labeling; defaults remain unchanged.
- [ ] #2 Instantaneous --equal-bin and --bins cannot be combined; malformed bin groups fail clearly.
- [ ] #3 Focused tests and real diagnostic plotting smoke checks pass without solver runs.
<!-- AC:END -->
