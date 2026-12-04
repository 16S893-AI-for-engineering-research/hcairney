---
id: TASK-141
title: Show generation best and worst velocity in CMA training animation
status: Done
assignee:
  - '@openai'
created_date: '2026-11-22 02:04'
updated_date: '2026-11-22 02:06'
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
- [x] #1 History panel omits the generation mean line and legend entry.
- [x] #2 Velocity panel shows generation best, generation worst, current best and reference with matching history styles.
- [x] #3 Tests cover completed-segment selection, ties and frame revisits.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Test generation extreme selection while preserving the shared winner reader. 2. Load best/worst profiles and update matching velocity lines per frame; remove the history mean. 3. Run animation and related regression tests and inspect a rendered preview.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified with .venv/bin/python -m pytest tests/test_animate_cma_training.py tests/test_animate_model_properties.py -q (43 passed). Inspected /tmp/cma-training-preview.png using synthetic profiles: legends, matching styles and layout are clear. Shared read_winners API remains compatible. No full-run movie regenerated.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Removed the generation mean from the animation history and added per-generation best/worst velocity profiles alongside current best and reference. Completed-segment and first-tie selection, matching styles and frame revisits are covered by 43 passing animation tests; synthetic rendered preview inspected.
<!-- SECTION:FINAL_SUMMARY:END -->
