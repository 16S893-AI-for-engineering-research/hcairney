---
id: TASK-125
title: Rebuild canonical solver for current precursor schedule format
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-17 07:46'
updated_date: '2026-11-17 07:48'
labels: []
dependencies: []
documentation:
  - docs/build-charles.md
type: chore
ordinal: 123000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Approved build-only follow-up to precursor_Re2000_l0ext_const0p0289_txe1_3m startup failure: existing executable predates DSM precursor schedule support. Preserve existing runs, configurations, source edits and historical binaries.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Current native libraries and canonical solver clean-build with documented TXE1 profile
- [ ] #2 Dependencies and sm_70 images inspected; build logs, backups and hashes retained
- [ ] #3 No solver execution or run/configuration changes; existing source and historical binaries preserved
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Check active jobs and local paths; back up canonical executable and archives; clean-build native-txe1 and canonical solver in a CPU-only debug-gpu allocation; inspect executable and verify preserved files.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Submitted CPU-only Slurm job 6270574: debug-gpu/default_group,4 CPUs,16GiB,30min,no GPU. Preflight found no active jobs or solver processes. Backups, source/run/historical manifests and reproducible script retained in build/task125/. No solver launch authorized.
<!-- SECTION:NOTES:END -->
