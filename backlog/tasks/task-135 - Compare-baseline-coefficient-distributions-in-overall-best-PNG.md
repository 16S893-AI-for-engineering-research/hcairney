---
id: TASK-135
title: Compare baseline coefficient distributions in overall-best PNG
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-18 05:50'
updated_date: '2026-11-18 05:51'
labels: []
dependencies: []
ordinal: 132000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The best-actor still currently shows only its own coefficient distribution. Add DSM dataset and constant-actor distributions to compare coefficient use, pooling train and validation targets and clipping negative DSM targets at zero only.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Overall-best PNG overlays a green DSM histogram pooled from train and validation cs2_raw values clipped at zero, on the best actor bin edges with per-dataset relative frequencies.
- [ ] #2 Overall-best histogram includes an orange constant-actor line at 0.0289; movie and upper profile panels retain their existing behavior and styles.
- [ ] #3 Dataset path is configurable with the supplied dataset as default; tests verify pooling, clipping, bin boundaries, normalization, invalid inputs, and export.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Stream both DSM JSONL splits, validate finite targets, clip negatives at zero, and accumulate counts on the selected actor edges; normalize by all pooled samples, including any outside the saved range.
2. Add a configurable DSM dataset path and include a green unfilled DSM histogram and orange constant coefficient line only in the overall-best PNG.
3. Test pooling, clipping and edge rules with small fixtures, test export/style behavior, and regenerate and visually inspect the real-run PNG.
<!-- SECTION:PLAN:END -->
