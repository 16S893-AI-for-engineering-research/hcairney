---
id: TASK-122
title: Organize per-generation best CMA analysis frames and movies
status: Done
assignee:
  - '@openai'
created_date: '2026-11-16 22:38'
updated_date: '2026-11-16 22:45'
labels: []
dependencies: []
ordinal: 120000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need one chronological view of the best candidate in every generation across run segments, reusing rendered figures rather than running plotters again.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Existing segment analysis remains unchanged; best candidates are selected by minimum fitness across segments for each generation.
- [x] #2 Available histogram, velocity, cs2, musgs, and stress frames are organized under best without rerendering, for persistent and fresh-process runs.
- [x] #3 Best-frame movies are produced and an organize-only command supports existing rendered runs; tests and usage documentation cover the workflow.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a standalone organizer selecting minimum-fitness result per generation across all segments, using relative links to existing PNG frames and summary step bounds for persistent runs.
2. Integrate it into the analysis wrapper with an organize-only option; support movies directly inside best quantity folders.
3. Test selection, frame mapping, repeat runs, failure handling, and movie calls; document usage and run the related regression tests.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented relative-link organizer and --organize-only analysis mode. Minimum fitness is selected across all accepted results per generation (including available results for a running generation); ties keep first segment/record order. Fresh frames match worker_episode; persistent frames match activation < step <= end. Sources are unchanged; stale best links/movies are refreshed. Verification: 32 focused tests pass; broader related suite has 131 passes and one unrelated existing failure in unchanged test_plot_cma_history.py::test_diagnostic_values_and_shading. Fixed pre-existing reference-setting test assumption without changing Re2000. Real ffmpeg/ffprobe smoke test encoded a two-frame best/plots/out.mp4. bash -n and git diff --check pass.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added best-generation frame organization without rerendering, automatic best movies, an organize-only workflow, and README usage. Verified with 32 focused tests, a real two-frame ffmpeg encoding, and shell/diff checks; broader suite has one unrelated history-plot assertion failure.
<!-- SECTION:FINAL_SUMMARY:END -->
