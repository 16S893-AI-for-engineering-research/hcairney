---
id: TASK-067
title: Support direct-force progression plots
status: To Do
assignee: []
created_date: '2026-11-06 16:16'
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
