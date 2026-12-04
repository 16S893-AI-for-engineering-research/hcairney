---
id: TASK-125
title: Rebuild canonical solver for current precursor schedule format
status: Done
assignee:
  - '@pi'
created_date: '2026-11-17 07:46'
updated_date: '2026-11-17 07:51'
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
- [x] #1 Current native libraries and canonical solver clean-build with documented TXE1 profile
- [x] #2 Dependencies and sm_70 images inspected; build logs, backups and hashes retained
- [x] #3 No solver execution or run/configuration changes; existing source and historical binaries preserved
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Check active jobs and local paths; back up canonical executable and archives; clean-build native-txe1 and canonical solver in a CPU-only debug-gpu allocation; inspect executable and verify preserved files.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Submitted CPU-only Slurm job 6270574: debug-gpu/default_group,4 CPUs,16GiB,30min,no GPU. Preflight found no active jobs or solver processes. Backups, source/run/historical manifests and reproducible script retained in build/task125/. No solver launch authorized.

Job 6270574 COMPLETED 0:0 in 2m43s on d-7-1-2; peak batch RSS1894772K. Clean-built both native archives and canonical solver/common/core using documented TXE1 profile. ldd resolved all dependencies; cuobjdump listed 36 sm_70 ELF and 36 PTX images. Updated precursor check strings present; obsolete combined check absent. All 1503 preserved source/config/run/historical files and backup checksums verified, before/after git status identical, git diff --check passed. No tests, solver or GPU execution. Evidence build/task125/.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Rebuilt native-txe1 and cleanly relinked canonical CharLES after precursor schedule format change. CPU-only job6270574 and non-executing dependency/CUDA-image inspections passed. Executable SHA256 4349de6815d24e1016cf18f26581cf4f27290265d19ad358c29aaec695683310. Logs/backups/manifests: build/task125/. No solver launch or run/configuration changes.
<!-- SECTION:FINAL_SUMMARY:END -->
