---
id: TASK-133
title: Animate generation-best CMA model properties
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-18 04:21'
updated_date: '2026-11-18 04:26'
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
- [ ] #1 Script accepts a CMA run and exports MP4 or GIF with one frame per completed generation and retained baseline curves.
- [ ] #2 Profiles use only the winning candidate's final collection endpoints; the histogram uses that winner's recorded rollout counts.
- [ ] #3 Axes remain fixed across frames and tests cover selection, normalization, missing data, and export.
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
<!-- SECTION:NOTES:END -->
