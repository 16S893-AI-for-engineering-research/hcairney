---
id: TASK-079
title: Allow unpinned concurrent CMA GPU-sharing jobs
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-09 09:34'
updated_date: '2026-11-09 09:37'
labels: []
dependencies: []
ordinal: 78000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User moved configs to the original checkout and wants scheduler-selected nodes with all four cases submitted together. Keep solver and outputs in the development checkout; do not submit jobs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Moved configs have no fixed compute-node requirement and retain development solver/output paths.
- [ ] #2 A minimal one-config Slurm script supports four independent one-GPU submissions and resolves placement from each allocation without changing source configs.
- [ ] #3 Static and CPU-only checks cover node substitution and path preservation for all four cases; document resources and approval boundaries.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Replace fixed nodes with an allocation placeholder in the user-moved configs; point solver and outputs to the development checkout. 2. Add a minimal one-config Slurm script following slurm-precursor-minimal-txe1.sh, with a retained allocation-specific config and no separate launcher. 3. Validate shell syntax, configuration rendering and CPU-only preparation for all cases; document four independent submissions without executing jobs.
<!-- SECTION:PLAN:END -->
