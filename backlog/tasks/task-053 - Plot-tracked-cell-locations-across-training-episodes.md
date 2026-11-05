---
id: TASK-053
title: Plot tracked-cell locations across training episodes
status: Done
assignee:
  - '@pi'
created_date: '2026-11-05 19:10'
updated_date: '2026-11-05 19:13'
labels: []
dependencies: []
ordinal: 56000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user needs to inspect where tracked cells lie in y during a live training run without changing training. Saved episode selections and mesh coordinates already provide the data, but planned future episodes must not be mistaken for completed training.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A script accepts a parent run directory and saves a relative-frequency histogram and episode-by-position heatmap using completed episodes only.
- [x] #2 Users can select a single completed episode for the histogram and set the histogram bin count and output directory.
- [x] #3 Tests cover frequency arithmetic, completed-episode filtering, repeated cells across episodes, and plot generation; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read selections and mesh y coordinates, matching completed episode IDs across segment journals and ignoring an unfinished trailing journal line.
2. Add shared equal-width y/h bins, cumulative or selected-episode frequency histogram, and a per-episode normalized heatmap.
3. Test filtering, arithmetic, bad inputs and CLI output; document usage and smoke-test the supplied run.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented scripts/plot_tracked_cells.py and README usage. Counts each selected cell once per completed episode, deduplicates resumed journal scores and skips unfinished trailing lines. Uses equal-width signed y/h bins; --episode is the 1-based completed episode number and affects only the histogram. Verification: 95 plotting tests passed, including 11 new tests; generated and visually inspected both plots for the supplied run (84 episodes, 10,752 selections). Also exercised --episode 1 --bins 60 on the supplied run. git diff --check passed. No solver/GPU runs or training input/log changes.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added run-directory plotting script for cumulative or single-episode tracked-cell frequencies and an all-completed-episode heatmap, with bin/output options and documented usage. Verified by 95 passing plotting tests and real-run image generation and inspection.
<!-- SECTION:FINAL_SUMMARY:END -->
