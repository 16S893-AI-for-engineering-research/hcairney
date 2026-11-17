---
id: TASK-127
title: Configure extended-mesh Re2000 CMA from constant actor
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-17 17:08'
labels: []
dependencies: []
ordinal: 125000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User approved a new configuration based on the 23-bin fresh-process Re2000 campaign, starting from constant C_S^2=0.0289 and the extended DSM restart. Use the reviewed manual scales with sigma0 0.1; configuration only, no campaign launch.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 New config selects constant actor, extended mesh and requested DSM restart, manual scales and sigma0 0.1
- [ ] #2 Each candidate uses 100k warmup and 150k collection with matching probe timing; other template settings retained
- [ ] #3 README records settings and local validation succeeds without campaign preparation or submission
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the reviewed campaign into a separate configuration and update agreed inputs and timings. 2. Document settings and run read-only input validation.
<!-- SECTION:PLAN:END -->
