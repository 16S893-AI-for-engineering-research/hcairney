---
id: TASK-150
title: Diagram actor–critic and CMA-ES training
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-12-03 04:08'
updated_date: '2026-12-03 04:09'
labels: []
dependencies: []
documentation:
  - docs/live-run.md
  - docs/cma-controller.md
type: docs
ordinal: 146000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a quick visual explanation of the shared CharLES scoring process and the two different learning loops.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An SVG shows the fixed-policy solver window and the distinct actor–critic and CMA-ES feedback loops, consistent with the implemented paths.
- [ ] #2 The generator and PNG preview accompany the SVG; SVG lint reports zero findings and the preview is visually checked.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Check live actor–critic collection and update code, plus CMA generation and evaluation behavior.
2. Draw parallel feedback loops and identify what each learns from the CharLES collection window.
3. Generate SVG and PNG, check lint, and inspect the preview.
<!-- SECTION:PLAN:END -->
