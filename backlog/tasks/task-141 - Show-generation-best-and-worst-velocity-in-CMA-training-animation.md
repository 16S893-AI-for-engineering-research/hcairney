---
id: TASK-141
title: Show generation best and worst velocity in CMA training animation
status: To Do
assignee: []
created_date: '2026-11-22 02:04'
labels: []
dependencies: []
ordinal: 138000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare the velocity spread within each generation with the best-so-far profile, without the generation mean cluttering the history panel.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 History panel omits the generation mean line and legend entry.
- [ ] #2 Velocity panel shows generation best, generation worst, current best and reference with matching history styles.
- [ ] #3 Tests cover completed-segment selection, ties and frame revisits.
<!-- AC:END -->
