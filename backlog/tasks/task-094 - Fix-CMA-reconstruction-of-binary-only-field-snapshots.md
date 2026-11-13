---
id: TASK-094
title: Fix CMA reconstruction of binary-only field snapshots
status: To Do
assignee: []
created_date: '2026-11-13 00:43'
labels: []
dependencies: []
type: bug
ordinal: 91000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The real Re550 level0 precursor exports binary fields without samples.tsv. Offline CMA reconstruction fails while hashing sources because it unconditionally requires this optional sample file.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Reconstruction succeeds for valid binary-only snapshots and retains source integrity checks.
- [ ] #2 Regression tests cover absent and present samples.tsv and missing required fields remain errors.
<!-- AC:END -->
