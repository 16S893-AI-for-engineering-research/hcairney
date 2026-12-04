---
id: TASK-133
title: Animate generation-best CMA model properties
status: Done
assignee:
  - '@pi'
created_date: '2026-11-18 04:21'
updated_date: '2026-11-18 04:27'
labels: []
dependencies: []
ordinal: 130000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare how generation-best model properties evolve during CMA training while retaining DSM and constant-model baselines, with the same candidate's applied-coefficient distribution below.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script accepts a CMA run and exports MP4 or GIF with one frame per completed generation and retained baseline curves.
- [x] #2 Profiles use only the winning candidate's final collection endpoints; the histogram uses that winner's recorded rollout counts.
- [x] #3 Axes remain fixed across frames and tests cover selection, normalization, missing data, and export.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse completed-generation winner selection and existing collection/probe readers, resolving probes within the winning evaluation only.
2. Add a fixed-layout three-profile animation with retained baselines and a full-width normalized histogram, with MP4/GIF options.
3. Add focused fixture tests and run existing related tests, then export and inspect an animation from runs/r2ke-c01.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented winner-only collection and probe reading, fixed profile/histogram axes, retained comparison curves, MP4/GIF export, and optional histogram cropping without renormalization. Initial real-run export succeeded for 18 generations; inspected a rendered frame. Existing user changes were left untouched.

Verification: 65 related tests passed (including 17 new tests); fixture GIF export succeeded. Real runs/r2ke-c01 MP4 exported with 18 frames at 5 fps, 1200x800, confirmed using ffprobe. Inspected actual exported frame: labels and panels are readable. Used --histogram-xlim 0 0.04 for the delivered movie because the saved 0..0.5 range compresses this run distribution; default remains the full recorded range.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/animate_model_properties.py and focused tests. Retains DSM/constant curves, animates generation-best collection profiles and normalized rollout histogram with fixed axes, and supports MP4/GIF and optional histogram cropping. Verified with 65 passing tests, GIF fixture export, and an inspected 18-generation real-run MP4.
<!-- SECTION:FINAL_SUMMARY:END -->
