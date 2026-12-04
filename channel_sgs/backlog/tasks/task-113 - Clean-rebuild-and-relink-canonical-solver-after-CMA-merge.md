---
id: TASK-113
title: Clean rebuild and relink canonical solver after CMA merge
status: Done
assignee:
  - '@pi'
created_date: '2026-11-15 21:03'
updated_date: '2026-11-15 21:07'
labels: []
dependencies: []
type: chore
ordinal: 111000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User explicitly approved rebuilding native libraries and the original-checkout canonical solver after merge 9f7e1a2. Build and non-executing inspections only; preserve existing uncommitted edits, historical binaries, sibling worktree and run records.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Native libraries and canonical solver clean-build successfully using the TXE1 profile and explicit checkout paths
- [x] #2 Executable dependency and CUDA image inspections pass, with logs and hashes retained
- [x] #3 Existing source edits and historical binaries remain unchanged; no solver or GPU execution occurs
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Check active jobs, local settings and writable paths; retain pre-build identities and backup canonical binaries. 2. Submit one CPU-only debug-gpu build job (4 CPUs,16GiB,30min); clean-build native-txe1 and canonical CharLES using documented settings. 3. Inspect dependencies and sm_70 ELF/PTX, compare preserved files, record results and release allocation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Submitted build-only job 6262237: debug-gpu/default_group,4 CPUs,16GiB,30min,no GPU. Preflight found no active jobs/local solver; txe1 profile selected. Preserved canonical executable/native archives in build/task113/backup; tracked non-backlog file and historical executable hashes retained. User config/test edits left untouched. Evidence and reproducible script: build/task113/. No solver execution.

Job6262237 COMPLETED0:0 on d-7-5-1 in2m34s; peak batch RSS1842212K;4CPUs/16GiB/no GPU. Both native-txe1 archives clean-built, canonical CharLES/common/core clean-built and linked with explicit project/native paths. ldd resolved all libraries; cuobjdump found35sm_70 ELF and35PTX units. Tracked non-backlog source, historical executable, backup hashes and before/after git status all match. git diff --check passed. No tests, solver launch or GPU execution. Evidence build/task113/{build.log,after.sha256,ldd.txt,cuda-elf.txt,cuda-ptx.txt,accounting.txt,source-after.txt,historical-after.txt}; backup retained.

Correction: inspection output contains 36 sm_70 ELF images and 36 PTX units (not 35); both image-list files have 36 entries.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Cleanly rebuilt merged-main native libraries and relinked canonical CharLES in CPU-only Slurm job6262237. Build, dependency/CUDA-image inspections and preservation checks passed. Solver SHA256 e1db9f757954995cf09c94293b6837b5999893ce5b9f136c59b6cc3017f0a09d. Evidence build/task113/. No solver executed or run configuration changed.
<!-- SECTION:FINAL_SUMMARY:END -->
