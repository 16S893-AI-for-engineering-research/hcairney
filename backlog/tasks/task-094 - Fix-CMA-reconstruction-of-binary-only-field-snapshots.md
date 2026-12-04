---
id: TASK-094
title: Fix CMA reconstruction of binary-only field snapshots
status: Done
assignee:
  - '@pi'
created_date: '2026-11-13 00:43'
updated_date: '2026-11-13 00:46'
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
- [x] #1 Reconstruction succeeds for valid binary-only snapshots and retains source integrity checks.
- [x] #2 Regression tests cover absent and present samples.tsv and missing required fields remain errors.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reproduce binary-only reconstruction failure with a focused regression test. 2. Hash and compare optional source samples only when present while retaining mandatory all-cell viscosity checks. 3. Test missing required binaries, existing sample checks and run the CMA initialization regressions.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reproduced missing samples.tsv failure before the fix. Optional samples are hashed and compared when present; all-cell viscosity checks remain mandatory. CPU regression command: .venv/bin/python -m pytest tests/test_cma_initialization.py tests/test_cma_initialization_workflow.py -q: 32 passed. Tests cover binary-only reconstruction, required missing binary rejection, sample hash inclusion and corrupt text sample rejection. Full real-data reconstruction was not run.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Fixed binary-only CMA reconstruction by making direct-source text samples optional without weakening mandatory field/viscosity checks. Documented behavior; 32 CPU regression tests passed.
<!-- SECTION:FINAL_SUMMARY:END -->
