---
id: TASK-109
title: Support fresh-process CMA analysis with combined worker diagnostics
status: Done
assignee:
  - '@pi'
created_date: '2026-11-14 23:36'
updated_date: '2026-11-14 23:50'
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
- [x] #1 Each segment and worker has one cumulative and one instantaneous diagnostic plot overlaying evaluations with generation colorbars and correct objective weighting.
- [x] #2 Fresh-process probe frames and movies are generated under segment plots/, histograms/, and diagnostics/ outputs without collisions or lost evaluation ordering.
- [x] #3 Existing run layouts, missing-data skips, and error reporting remain covered by regression tests.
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

Implemented grouped evaluation discovery, shared generation colors for both diagnostic kinds, and instantaneous row parsing that keeps evaluations independent while retaining warmup samples and objective weighting. Fresh-process profile frames are evaluation-prefixed directly under segment plots/worker/ for existing movie assembly. Other legacy nested output paths remain unchanged. Corrected the pre-existing wrapper test expectation for history --ylim; left unrelated history coefficient behavior untouched.

Verification: 143 focused tests passed across CMA diagnostics, instantaneous/cumulative parsers, profiles, histograms, and analysis wrapper. History-only suite: 26 passed, 1 pre-existing failure (test_diagnostic_values_and_shading expects four coefficient traces; current implementation has three). bash -n and git diff --check passed. Full cma_analysis.sh smoke check on a temporary copy of w0 evaluations 1 and 2 from runs/mag03-fp succeeded: exactly two combined diagnostic PNGs, two profile frames, two histogram frames, and both movies; ffprobe confirmed two frames in each movie. Original run was not modified. Temporary outputs: /home/gridsan/hcairney/tmp/cma-fresh-analysis-rsyifc7r.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added fresh-process CMA analysis support without multiplying worker diagnostics. Both diagnostic kinds overlay evaluations with a generation colorbar; instantaneous traces use time elapsed since each policy install. Profile frames use evaluation prefixes so existing worker movie creation includes repeated solver steps in order. Verified by 143 focused passing tests and a successful real-data two-evaluation plotting/movie smoke check. One unrelated history test remains failing as at baseline.
<!-- SECTION:FINAL_SUMMARY:END -->
