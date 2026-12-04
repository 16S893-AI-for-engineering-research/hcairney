---
id: TASK-152
title: Diagram the live CMA-ES generation loop in detail
status: Done
assignee:
  - '@assistant'
created_date: '2026-12-03 04:21'
updated_date: '2026-12-03 04:23'
labels: []
dependencies: []
documentation:
  - docs/cma-controller.md
  - docs/cma-exchange.md
  - docs/cma-native-worker.md
modified_files:
  - docs/figures/cma_es_training.svg
  - docs/figures/cma_es_training.png
  - docs/figures/cma_es_training.py
type: docs
ordinal: 148000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Companion to the actor–critic figure: explain how the controller dispatches candidates to CharLES, gathers evaluation summaries, and produces the next generation and saved actors.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A color SVG traces candidate scheduling, worker activation and scoring, result transfer, and the full-population optimizer update; distinguishes continuous and fresh-process evaluations.
- [x] #2 The generator and PNG accompany the SVG; lint has zero findings and the preview is visually checked.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Check controller, worker exchange, and collector behavior for both evaluation modes.
2. Draw worker, TCP, and controller lanes with separate paths for queued candidates and completed generations.
3. Generate and lint the SVG and visually inspect its preview.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Created the color companion flowchart for CMA-ES, showing dispatch, GPU activation and scoring, both worker modes, the generation barrier, and optimizer publication. SVG lint reported zero findings and the PNG was visually checked.
<!-- SECTION:FINAL_SUMMARY:END -->
