---
id: TASK-088
title: Plot wall friction velocity during training
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-11 17:23'
updated_date: '2026-11-11 17:23'
labels: []
dependencies: []
ordinal: 85000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Inspect wall friction drift from a specified CharLES force_all.dat without reconstructing flow fields; use combined streamwise wall force and wall area with reference density.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script plots instantaneous friction velocity versus recorded step and saves an image.
- [ ] #2 Dashed reference defaults to 1 and is configurable; density defaults to 1.
- [ ] #3 Tests cover conversion, invalid input, and plotting/CLI output.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a tested reader for step, combined area, viscous streamwise force and force scaling. 2. Add plot and CLI following existing script conventions, with reference and density options. 3. Run focused tests and render the supplied force file.
<!-- SECTION:PLAN:END -->
