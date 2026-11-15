---
id: TASK-110
title: Plot CMA collection-window stress profiles
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-15 00:26'
updated_date: '2026-11-15 00:27'
labels: []
dependencies: []
ordinal: 108000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Velocity plots do not show how molecular, resolved, and modeled stresses contribute to momentum transport. Add worker stress frames normalized by wall force from the matching collection window, including fresh-process runs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Plot molecular, resolved, modeled, total and linear reference with separate signed channel halves
- [ ] #2 Normalize using matching campaign collection force samples with scaling and both-wall area handled correctly
- [ ] #3 Integrate with analysis and support fresh-process filenames, missing data, and useful errors
- [ ] #4 Tests cover stress arithmetic, windows, discovery and plotting
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for stress decomposition and collection windows, then implement a standalone plotter using force normalization already provided by read_utau.
2. Discover continuous and fresh-process probe files, use segment/campaign evaluation settings and worker start steps, and reject mismatched windows or incomplete force sampling.
3. Write comparable frames to segment/stress_profiles/worker and add a separate movie pass so velocity and stress frames are not mixed.
4. Run plotting regressions and a read-only calculation plus temporary-directory rendering using the supplied run.
<!-- SECTION:PLAN:END -->
