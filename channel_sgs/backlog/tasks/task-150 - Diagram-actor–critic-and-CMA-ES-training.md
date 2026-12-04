---
id: TASK-150
title: Diagram actor–critic and CMA-ES training
status: Done
assignee:
  - '@assistant'
created_date: '2026-12-03 04:08'
updated_date: '2026-12-03 04:10'
labels: []
dependencies: []
documentation:
  - docs/live-run.md
  - docs/cma-controller.md
modified_files:
  - docs/figures/training_flowchart.svg
  - docs/figures/training_flowchart.png
  - docs/figures/training_flowchart.py
type: docs
ordinal: 146000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a quick visual explanation of the shared CharLES scoring process and the two different learning loops.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 An SVG shows the fixed-policy solver window and the distinct actor–critic and CMA-ES feedback loops, consistent with the implemented paths.
- [x] #2 The generator and PNG preview accompany the SVG; SVG lint reports zero findings and the preview is visually checked.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Check live actor–critic collection and update code, plus CMA generation and evaluation behavior.
2. Draw parallel feedback loops and identify what each learns from the CharLES collection window.
3. Generate SVG and PNG, check lint, and inspect the preview.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Created the side-by-side live actor–critic and CMA-ES flowchart. Cross-checked diagrams against the learning coordinator, CMA controller and evaluation modes; SVG lint reported 0 findings and the PNG preview was visually checked.
<!-- SECTION:FINAL_SUMMARY:END -->
