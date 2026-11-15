---
id: TASK-113
title: Clean rebuild and relink canonical solver after CMA merge
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-15 21:03'
updated_date: '2026-11-15 21:04'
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
- [ ] #1 Native libraries and canonical solver clean-build successfully using the TXE1 profile and explicit checkout paths
- [ ] #2 Executable dependency and CUDA image inspections pass, with logs and hashes retained
- [ ] #3 Existing source edits and historical binaries remain unchanged; no solver or GPU execution occurs
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Check active jobs, local settings and writable paths; retain pre-build identities and backup canonical binaries. 2. Submit one CPU-only debug-gpu build job (4 CPUs,16GiB,30min); clean-build native-txe1 and canonical CharLES using documented settings. 3. Inspect dependencies and sm_70 ELF/PTX, compare preserved files, record results and release allocation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Submitted build-only job 6262237: debug-gpu/default_group,4 CPUs,16GiB,30min,no GPU. Preflight found no active jobs/local solver; txe1 profile selected. Preserved canonical executable/native archives in build/task113/backup; tracked non-backlog file and historical executable hashes retained. User config/test edits left untouched. Evidence and reproducible script: build/task113/. No solver execution.
<!-- SECTION:NOTES:END -->
