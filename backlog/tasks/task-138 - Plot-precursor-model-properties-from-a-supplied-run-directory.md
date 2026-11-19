---
id: TASK-138
title: Plot precursor model properties from a supplied run directory
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-19 18:02'
updated_date: '2026-11-19 18:02'
labels: []
dependencies: []
ordinal: 135000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare a fixed actor precursor with the same baselines and four-panel layout as the training overall-best PNG, without requiring a training campaign. The example run is not a default input.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 New script accepts a required precursor run directory and writes a four-panel PNG with existing comparisons.
- [ ] #2 Velocity and probe profiles average collection endpoints and channel halves equally; histogram pools samples from those same windows.
- [ ] #3 Tests cover averaging, pooled counts, missing or inconsistent data, and command-line output.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse collection profile readers and the existing overall-best four-panel layout, with precursor labels.
2. Pool validated coefficient counts for exactly the selected collection endpoints.
3. Add focused tests, run related regressions, and generate an example PNG.
<!-- SECTION:PLAN:END -->
