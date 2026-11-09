---
id: TASK-079
title: Allow unpinned concurrent CMA GPU-sharing jobs
status: To Do
assignee: []
created_date: '2026-11-09 09:34'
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
- [ ] #2 An array launcher submits four independent one-GPU cases and resolves placement from each allocation without changing source configs.
- [ ] #3 Static and CPU-only checks cover node substitution, path preservation and all four array mappings; document resource and approval boundaries.
<!-- AC:END -->
