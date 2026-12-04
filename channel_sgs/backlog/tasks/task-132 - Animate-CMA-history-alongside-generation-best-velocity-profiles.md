---
id: TASK-132
title: Animate CMA history alongside generation-best velocity profiles
status: Done
assignee:
  - '@openai'
created_date: '2026-11-18 02:27'
updated_date: '2026-11-18 02:31'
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
- [x] #1 New CLI exports a movie with synchronized history cursor and generation-best collection velocity, plus configurable Re2000 reference.
- [x] #2 Panels have equal-height boxes, requested titles and error label, padded generation digits, and reordered title-case history legend.
- [x] #3 Tests cover candidate selection, endpoint averaging, frame updates and export validation.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse history plotting and initial-comparison folding, normalization and mapping readers. Select minimum-fitness results from the segment supplying each completed generation. 2. Add fixed-layout animation with one frame per generation and MP4/GIF export. 3. Test endpoint selection, frame styling and CLI checks; render the supplied run.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified 47 relevant tests pass (one pre-existing coefficient diagnostic test excluded after reproducing its three-versus-four line mismatch against unmodified HEAD). Rendered runs/r2ke-c01/cma_training.mp4: 15 frames, 1800x750, 5 fps, 3 seconds; also exported /tmp/cma-training-test.gif. Inspected final-frame preview: aligned boxes, fixed title, requested labels and legend. Existing history and comparison scripts only gain optional axis/mapping/filter arguments; their defaults remain unchanged.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/animate_cma_training.py with generation-best endpoint profiles, fixed reference, synchronized red history cursor, aligned panels, padded titles, and MP4/GIF CLI export. Tested candidate selection/resume behavior, endpoint averaging/filtering, frame layout/updates and invalid options. Verified real-run MP4 and GIF export; 47 relevant tests pass, with one unrelated pre-existing history diagnostic failure documented.
<!-- SECTION:FINAL_SUMMARY:END -->
