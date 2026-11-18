---
id: TASK-132
title: Animate CMA history alongside generation-best velocity profiles
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-18 02:27'
updated_date: '2026-11-18 02:28'
labels: []
dependencies: []
ordinal: 129000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Show how generation-best velocity profiles evolve alongside the complete training history, using collection endpoint data and the initial-comparison normalization.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 New CLI exports a movie with synchronized history cursor and generation-best collection velocity, plus configurable Re2000 reference.
- [ ] #2 Panels have equal-height boxes, requested titles and error label, padded generation digits, and reordered title-case history legend.
- [ ] #3 Tests cover candidate selection, endpoint averaging, frame updates and export validation.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse history plotting and initial-comparison folding, normalization and mapping readers. Select minimum-fitness results from the segment supplying each completed generation. 2. Add fixed-layout animation with one frame per generation and MP4/GIF export. 3. Test endpoint selection, frame styling and CLI checks; render the supplied run.
<!-- SECTION:PLAN:END -->
