---
id: TASK-109
title: Support fresh-process CMA analysis with combined worker diagnostics
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-14 23:36'
updated_date: '2026-11-14 23:38'
labels: []
dependencies: []
ordinal: 107000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Fresh-process runs place solver outputs in separate worker evaluation directories. Analysis must combine diagnostic generations without multiplying plots, while preserving segment-local plots, histograms, and movies and support for persistent runs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Each segment and worker has one cumulative and one instantaneous diagnostic plot overlaying evaluations with generation colorbars and correct objective weighting.
- [ ] #2 Fresh-process probe frames and movies are generated under segment plots/, histograms/, and diagnostics/ outputs without collisions or lost evaluation ordering.
- [ ] #3 Existing run layouts, missing-data skips, and error reporting remain covered by regression tests.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add regression coverage for grouped fresh-process worker diagnostics, generation colors, and repeated probe steps.
2. Group diagnostics per worker while preserving non-evaluation nested paths; reuse validated instantaneous row parsing to overlay independent evaluations on elapsed evaluation time.
3. Flatten fresh-process probe frames into ordered, evaluation-prefixed worker frames so existing movie assembly covers all evaluations. Retain histogram and history discovery, which already use segment records.
4. Run plotting regressions and a small real-data analysis/movie smoke check without launching simulations.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Baseline: 80 passed, 2 existing failures: wrapper expectation omits history --ylim 0 0.1; history coefficient test expects four lines but current plot has three. User-staged config files are unrelated and will not be changed.
<!-- SECTION:NOTES:END -->
