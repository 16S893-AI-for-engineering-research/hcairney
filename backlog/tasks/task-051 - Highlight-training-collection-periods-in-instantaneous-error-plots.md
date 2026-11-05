---
id: TASK-051
title: Highlight training collection periods in instantaneous error plots
status: Done
assignee:
  - '@openai'
created_date: '2026-11-05 17:44'
updated_date: '2026-11-05 17:45'
labels: []
dependencies: []
references:
  - scripts/plot_instantaneous_error.py
ordinal: 54000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Training error plots currently hide the distinction between warmup and collection. Use the diagnostic CSV metadata to make collection periods visible without highlighting precursor measurement periods.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Both global and bin plots shade consecutive training collection entries transparent red over the full axes height, without spanning intervening warmup entries.
- [x] #2 Precursor rows and CSVs without phase/run metadata remain unshaded; repeated bin rows do not duplicate shading.
- [x] #3 Tests cover metadata selection, period boundaries, both plot modes, and CLI output; plotting documentation explains shading.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve existing history reader outputs; read optional training/collection metadata into unique solver steps.
2. Test and add full-height transparent red spans from the first to last sampled entry of each consecutive collection group, with no extrapolation across warmup.
3. Wire both CLI modes, document sample-boundary behavior, and run plotting regression tests.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Preserved history-reader return values and added optional metadata selection. Spans cover first through last sampled collection endpoint, not inferred phase boundaries; a singleton group has zero width. Verification: .venv/bin/python -m pytest tests/test_plot_instantaneous_error.py -q: 21 passed, including full-height span geometry and actual CLI PNG comparisons in both modes. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added transparent red, full-height collection shading to both instantaneous error plot modes for training runs only. Precursor and metadata-free CSVs stay unshaded. Documented sample boundaries; all 21 plotting tests pass.
<!-- SECTION:FINAL_SUMMARY:END -->
