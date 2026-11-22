---
id: TASK-142
title: Align CMA comparison axes and replace constant baseline with No SGS
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-22 02:33'
updated_date: '2026-11-22 02:33'
labels: []
dependencies: []
ordinal: 139000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Make the model-properties movie and mean-versus-candidate plots directly comparable, using the existing initial-comparison No SGS velocity baseline and styling.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Both requested scripts omit constant actor profiles, histogram lines, and legend entries without requiring constant-run data.
- [ ] #2 Corresponding velocity, coefficient, and viscosity x limits and ticks match; coefficient spans 0–0.035 with 0.01 ticks and viscosity spans 0–25 with 5 ticks.
- [ ] #3 Both outputs include No SGS velocity using the same data reader and line style as plot_initial_comparison.py; regression tests pass.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Extend shared figure helpers to support no constant baseline and the existing No SGS velocity profile, preserving other callers.
2. Update both requested CLIs to load No SGS instead of constant data and use matching fixed axes.
3. Update regression tests and check PNG/GIF exports and layout.
<!-- SECTION:PLAN:END -->
