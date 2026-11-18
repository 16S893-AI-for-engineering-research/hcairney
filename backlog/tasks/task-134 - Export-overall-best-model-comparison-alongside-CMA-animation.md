---
id: TASK-134
title: Export overall-best model comparison alongside CMA animation
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-18 05:26'
updated_date: '2026-11-18 05:26'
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
- [ ] #1 Running animate_model_properties saves an additional PNG for the minimum-fitness winner across completed generations, including when that winner is not from the final generation.
- [ ] #2 PNG retains the profile and histogram layout with DSM green triangles, constant actor orange squares, and overall best solid blue circles; movie styles remain unchanged.
- [ ] #3 PNG uses the requested DPI and histogram limits, has a documented output path, and automated export and selection tests pass.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse accepted completed-generation winners and attach recorded fitness to each loaded frame.
2. Reuse the existing figure layout with configurable actor label/line style for an overall-best still, selecting minimum fitness (earliest generation on ties).
3. Save an additional MOVIE_STEM_best.png at the requested DPI and histogram limits, document the naming, and verify with tests and the real run.
<!-- SECTION:PLAN:END -->
