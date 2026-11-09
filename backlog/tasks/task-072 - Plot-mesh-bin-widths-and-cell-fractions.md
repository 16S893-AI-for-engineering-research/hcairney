---
id: TASK-072
title: Plot mesh-bin widths and cell fractions
status: To Do
assignee: []
created_date: '2026-11-09 04:08'
labels: []
dependencies: []
ordinal: 75000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Make bin spacing and the distribution of mesh cells visible together from an existing mapping artifact. User requested full-width bars for an initial visual review.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script accepts a mapping JSON and saves a figure with full-width bars at the saved edges, ticks at every edge, and x limits -1 to 1.
- [ ] #2 Bar heights are counts divided by total mesh population, not volume fractions or density.
- [ ] #3 Tests cover geometry, fractions, invalid input, and command-line output; generate an example from the 11-bin artifact.
<!-- AC:END -->
