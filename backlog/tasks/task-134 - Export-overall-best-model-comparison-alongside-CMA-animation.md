---
id: TASK-134
title: Export overall-best model comparison alongside CMA animation
status: Done
assignee:
  - '@pi'
created_date: '2026-11-18 05:26'
updated_date: '2026-11-18 05:28'
labels: []
dependencies: []
ordinal: 131000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A still comparison of the strongest actor is needed in addition to the generation-by-generation movie, without manually choosing a movie frame.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Running animate_model_properties saves an additional PNG for the minimum-fitness winner across completed generations, including when that winner is not from the final generation.
- [x] #2 PNG retains the profile and histogram layout with DSM green triangles, constant actor orange squares, and overall best solid blue circles; movie styles remain unchanged.
- [x] #3 PNG uses the requested DPI and histogram limits, has a documented output path, and automated export and selection tests pass.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse accepted completed-generation winners and attach recorded fitness to each loaded frame.
2. Reuse the existing figure layout with configurable actor label/line style for an overall-best still, selecting minimum fitness (earliest generation on ties).
3. Save an additional MOVIE_STEM_best.png at the requested DPI and histogram limits, document the naming, and verify with tests and the real run.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reused existing four-panel figure with configurable actor label/line style. Minimum recorded fitness across accepted completed-generation winners selects the still; ties use earliest generation. Added PNG beside the movie using MOVIE_STEM_best.png, sharing DPI and histogram limits. Verified with 40 passing related tests, including nonfinal best, tied fitness, retained styles, GIF+PNG export and PNG DPI checks. Exported real run with 20 generations: overall best is generation 18, fitness 0.0035096464388229827. Inspected PNG layout; image is 3600x2100 at 300 DPI.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Script now automatically exports an overall-best PNG alongside the movie, retaining baseline styles and using solid blue circles for Overall Best. Tested selection, tie behavior, styles and export; 40 related tests pass. Generated and visually checked runs/r2ke-c01/model_properties_best.png.
<!-- SECTION:FINAL_SUMMARY:END -->
