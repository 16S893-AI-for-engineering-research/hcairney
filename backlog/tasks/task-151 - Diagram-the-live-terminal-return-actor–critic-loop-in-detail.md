---
id: TASK-151
title: Diagram the live terminal-return actor–critic loop in detail
status: Done
assignee:
  - '@assistant'
created_date: '2026-12-03 04:13'
updated_date: '2026-12-03 04:17'
labels: []
dependencies: []
documentation:
  - docs/live-run.md
  - docs/live-boundary.md
  - docs/live-transport.md
modified_files:
  - docs/figures/terminal_return_actor_critic.svg
  - docs/figures/terminal_return_actor_critic.png
  - docs/figures/terminal_return_actor_critic.py
type: docs
ordinal: 147000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Explain where live training data is collected, what crosses the solver and learner boundary, and how the resulting behavior actor is applied to the flow.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A color SVG distinguishes solver, transport, and learner, and accurately traces data collection, replay, optimization, snapshot deployment, and next-episode activation.
- [x] #2 The generator and PNG preview accompany the SVG; lint has zero findings and the preview is visually checked.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Verify the collection, boundary transaction, optimization and solver activation contracts against code and documentation.
2. Make a color swimlane diagram with separate collection branches and directional upload/download arrows.
3. Generate SVG and PNG, run lint, and inspect the rendered preview.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Created a color swimlane flowchart tracing GPU inference and both collection paths, same-host TCP transfer and replay handoff, CPU updates, and frozen actor deployment. Cross-checked against the live implementation, ran standalone SVG lint (zero findings), and inspected the PNG preview.
<!-- SECTION:FINAL_SUMMARY:END -->
