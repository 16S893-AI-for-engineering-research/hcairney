---
id: TASK-152
title: Diagram the live CMA-ES generation loop in detail
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-12-03 04:21'
updated_date: '2026-12-03 04:21'
labels: []
dependencies: []
documentation:
  - docs/cma-controller.md
  - docs/cma-exchange.md
  - docs/cma-native-worker.md
type: docs
ordinal: 148000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Companion to the actor–critic figure: explain how the controller dispatches candidates to CharLES, gathers evaluation summaries, and produces the next generation and saved actors.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A color SVG traces candidate scheduling, worker activation and scoring, result transfer, and the full-population optimizer update; distinguishes continuous and fresh-process evaluations.
- [ ] #2 The generator and PNG accompany the SVG; lint has zero findings and the preview is visually checked.
<!-- AC:END -->
