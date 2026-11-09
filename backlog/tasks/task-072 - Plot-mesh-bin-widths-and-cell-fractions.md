---
id: TASK-072
title: Plot mesh-bin widths and cell fractions
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-09 04:08'
updated_date: '2026-11-09 04:08'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse the mapping validator and existing plotting-script conventions.
2. Test bar widths, edge ticks, population fractions, and input rejection, then implement the standalone script.
3. Run focused tests and save an 11-bin preview outside active-run directories.
<!-- SECTION:PLAN:END -->
