---
id: TASK-137
title: >-
  Rebuild merged-main native libraries and clean-relink solver for r2kec01
  precursors
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-19 07:21'
updated_date: '2026-11-19 07:22'
labels: []
dependencies: []
type: chore
ordinal: 134000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User approved native rebuild and preferred clean canonical solver rebuild after merging cma-development at a1917a4. Build only on debug-gpu; do not prepare or launch precursors.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Native and adapter archives are rebuilt from merged main with the TXE1 profile
- [ ] #2 Canonical solver is clean-rebuilt and linked against those archives, with dependency and CUDA image inspection recorded
- [ ] #3 Logs and before/after identities are retained; no solver or GPU test is run
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Check active runs and local build paths. 2. Submit CPU-only debug-gpu build: configure native-txe1, clean-build native archives, vclean and rebuild canonical solver. 3. Inspect dependencies and CUDA images, retain logs and hashes, report results without running solver.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Submitted build-only debug-gpu job 6281110 on d-7-1-2 (4 CPUs, 16 GiB, 30 minutes, no GPU requested). Rebuild script artifacts/task137/build.sh; evidence artifacts/task137/build-6281110/. Before executable and native archive bytes retained there. No active Slurm jobs or checkout symlinks found before submission.
<!-- SECTION:NOTES:END -->
