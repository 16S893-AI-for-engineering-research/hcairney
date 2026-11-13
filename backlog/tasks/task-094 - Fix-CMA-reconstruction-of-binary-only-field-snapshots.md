---
id: TASK-094
title: Fix CMA reconstruction of binary-only field snapshots
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-13 00:43'
updated_date: '2026-11-13 00:43'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reproduce binary-only reconstruction failure with a focused regression test. 2. Hash and compare optional source samples only when present while retaining mandatory all-cell viscosity checks. 3. Test missing required binaries, existing sample checks and run the CMA initialization regressions.
<!-- SECTION:PLAN:END -->
