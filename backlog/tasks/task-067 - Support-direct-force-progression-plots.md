---
id: TASK-067
title: Support direct-force progression plots
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-06 16:16'
updated_date: '2026-11-06 16:17'
labels: []
dependencies: []
ordinal: 70000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The force plotting script only reads PI logs; direct-force runs need acceleration comparison and separate error plots without changing the existing time axes or PI output.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Direct logs produce effective ax, baseline and direct ax together, plus a separate error plot.
- [ ] #2 Existing PI plots and time axes, including inspection windows, remain unchanged; tests cover both modes.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Test parsing the actual direct-force key=value log format. 2. Add direct acceleration and relative-error plots using existing time-axis helper and retain PI output. 3. Test direct CLI outputs, inspection windows and parser validation; run regression tests.
<!-- SECTION:PLAN:END -->
