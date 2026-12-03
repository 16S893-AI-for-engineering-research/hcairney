---
id: TASK-153
title: Draft a CMA solver handoff slide
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-12-03 05:44'
updated_date: '2026-12-03 05:45'
labels: []
dependencies:
  - TASK-152
documentation:
  - docs/cma-exchange.md
  - docs/cma-native-worker.md
type: docs
ordinal: 149000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
For a class presentation about agent-assisted development, the detailed CMA figure needs a separate, simpler companion focused on why a single solver evaluation requires careful coordination.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A slide-sized diagram shows the Python-to-native messages, policy activation, waiting, the warmup/collection distinction, and validated scoring before the generation update.
- [ ] #2 Supply the SVG, PNG, and generator; lint has zero findings and the PNG is visually checked.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Draw a two-lane sequence for one persistent-worker evaluation, with TCP messages between lanes and the native pieces inside the worker lane. 2. Render, lint, and inspect the slide preview.
<!-- SECTION:PLAN:END -->
