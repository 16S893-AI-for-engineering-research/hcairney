---
id: TASK-133
title: Animate generation-best CMA model properties
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-18 04:21'
updated_date: '2026-11-18 04:21'
labels: []
dependencies: []
ordinal: 130000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare how generation-best model properties evolve during CMA training while retaining DSM and constant-model baselines, with the same candidate's applied-coefficient distribution below.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script accepts a CMA run and exports MP4 or GIF with one frame per completed generation and retained baseline curves.
- [ ] #2 Profiles use only the winning candidate's final collection endpoints; the histogram uses that winner's recorded rollout counts.
- [ ] #3 Axes remain fixed across frames and tests cover selection, normalization, missing data, and export.
<!-- AC:END -->
