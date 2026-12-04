---
id: TASK-135
title: Compare baseline coefficient distributions in overall-best PNG
status: Done
assignee:
  - '@pi'
created_date: '2026-11-18 05:50'
updated_date: '2026-11-18 05:54'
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
- [x] #1 Overall-best PNG overlays a green DSM histogram pooled from train and validation cs2_raw values clipped at zero, on the best actor bin edges with per-dataset relative frequencies.
- [x] #2 Overall-best histogram includes an orange constant-actor line at 0.0289; movie and upper profile panels retain their existing behavior and styles.
- [x] #3 Dataset path is configurable with the supplied dataset as default; tests verify pooling, clipping, bin boundaries, normalization, invalid inputs, and export.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Stream both DSM JSONL splits, validate finite targets, clip negatives at zero, and accumulate counts on the selected actor edges; normalize by all pooled samples, including any outside the saved range.
2. Add a configurable DSM dataset path and include a green unfilled DSM histogram and orange constant coefficient line only in the overall-best PNG.
3. Test pooling, clipping and edge rules with small fixtures, test export/style behavior, and regenerate and visually inspect the real-run PNG.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added streaming DSM target histogram reader pooling train+validation, clipping only below zero and matching saved actor histogram edges. Frequencies use all pooled samples; out-of-range samples are not clipped at the upper edge or renormalized away. Added --dsm-dataset defaulting to the requested artifact. Overall-best PNG overlays an unfilled green DSM histogram and an orange vertical line at exactly 0.0289; shared legend retains the baseline colors. Movie histogram remains blue-only. Verified 54 related tests including pooling with unequal splits, boundaries, negative clipping, upper outliers, invalid targets/edges, missing splits, and GIF+PNG export. Regenerated real-run movie (21 generations) and 300-DPI best PNG using the full supplied dataset and visually inspected the resulting layout.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added DSM and constant coefficient distributions to the overall-best PNG only. DSM combines both dataset splits and clips negatives at zero; constant actor is an orange line at 0.0289. Dataset path is configurable. Verified with 54 passing tests and inspected runs/r2ke-c01/model_properties_best.png.
<!-- SECTION:FINAL_SUMMARY:END -->
