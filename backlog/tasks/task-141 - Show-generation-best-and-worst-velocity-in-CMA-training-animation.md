---
id: TASK-141
title: Show generation best and worst velocity in CMA training animation
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-22 02:04'
updated_date: '2026-11-22 02:04'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Test generation extreme selection while preserving the shared winner reader. 2. Load best/worst profiles and update matching velocity lines per frame; remove the history mean. 3. Run animation and related regression tests and inspect a rendered preview.
<!-- SECTION:PLAN:END -->
