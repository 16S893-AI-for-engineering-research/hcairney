---
id: TASK-098
title: Plot all CMA training worker probe profiles
status: To Do
assignee: []
created_date: '2026-11-13 07:01'
labels: []
dependencies: []
ordinal: 94000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Comparing worker velocity profiles across CMA segments currently requires plotting each probe file manually. Add a run-level plotting script using the existing probe conventions.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Every numbered probe file under each segment worker produces a PNG under segment/plots/worker; missing or empty probe folders are skipped.
- [ ] #2 All plots share labels and axis limits across the run, preserve existing profile formatting and normalization, and have only worker and step in titles.
- [ ] #3 Automated tests cover traversal, all timesteps, shared axes, output placement, and CLI errors.
<!-- AC:END -->
