---
id: TASK-088
title: Plot wall friction velocity during training
status: To Do
assignee: []
created_date: '2026-11-11 17:23'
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
