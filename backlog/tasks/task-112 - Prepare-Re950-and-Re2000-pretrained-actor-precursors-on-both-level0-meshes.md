---
id: TASK-112
title: Prepare Re950 and Re2000 pretrained-actor precursors on both level0 meshes
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-15 19:37'
updated_date: '2026-11-15 19:37'
labels: []
dependencies: []
ordinal: 110000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare the newly supplied level0 actors at their target Reynolds numbers on level0 and level0_coarse, using the existing Re550 precursor workflow without launching solver jobs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Four precursor pairs select the requested actors, meshes, matching forcing profiles and Reynolds numbers, with 500k settling and five 500k windows and existing 11-bin mappings.
- [ ] #2 Mesh-specific Re950 and Re2000 scoring references are prepared and validated from existing DNS data.
- [ ] #3 Checks and usage notes cover all four configurations and any starting-flow caveats.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the mesh-matched Re550 3M configurations, selecting each new actor, its documented Reynolds number, and matching forcing profile. Retain existing mesh-specific Re550 DSM starting flows and document the transition.
2. Add preparation and validation configs for all four mesh/Re reference combinations and generate the references on a CPU allocation.
3. Add focused configuration checks and usage notes; run CPU tests on debug-gpu without launching a solver.
<!-- SECTION:PLAN:END -->
