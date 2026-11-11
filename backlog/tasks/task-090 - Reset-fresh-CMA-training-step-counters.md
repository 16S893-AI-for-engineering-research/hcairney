---
id: TASK-090
title: Reset fresh CMA training step counters
status: To Do
assignee: []
created_date: '2026-11-11 18:01'
labels: []
dependencies: []
ordinal: 87000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Absolute restart steps shorten the first probe sampling interval when the new write interval does not divide the restart step. Fresh CMA runs should start their own step numbering while retaining flow fields and physical time.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Generated CMA inputs reset step to zero while user INIT remains rejected
- [ ] #2 Budgets and startup checks use zero-based training positions; original restart metadata and time are retained
- [ ] #3 Regression tests cover nonzero restart steps and documentation explains numbering
<!-- AC:END -->
