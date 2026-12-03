---
id: TASK-151
title: Diagram the live terminal-return actor–critic loop in detail
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-12-03 04:13'
updated_date: '2026-12-03 04:14'
labels: []
dependencies: []
documentation:
  - docs/live-run.md
  - docs/live-boundary.md
  - docs/live-transport.md
type: docs
ordinal: 147000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Explain where live training data is collected, what crosses the solver and learner boundary, and how the resulting behavior actor is applied to the flow.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A color SVG distinguishes solver, transport, and learner, and accurately traces data collection, replay, optimization, snapshot deployment, and next-episode activation.
- [ ] #2 The generator and PNG preview accompany the SVG; lint has zero findings and the preview is visually checked.
<!-- AC:END -->
