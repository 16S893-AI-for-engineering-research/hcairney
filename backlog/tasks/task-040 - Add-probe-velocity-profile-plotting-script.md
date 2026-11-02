---
id: TASK-040
title: Add probe velocity profile plotting script
status: To Do
assignee: []
created_date: '2026-11-02 07:32'
labels: []
dependencies: []
ordinal: 43000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare a selected conditional-probe snapshot against the Re550 mean profile without averaging across output files.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Select the highest probe timestep by default and support --step for an exact timestep.
- [ ] #2 Overlay both channel halves against the reference with wall-to-center y/h from 0 to 1 and a shared reference centerline velocity scale.
- [ ] #3 Save a plot and verify selection, coordinates, normalization, and useful input errors.
<!-- AC:END -->
