---
id: TASK-139
title: Compare CMA mean and candidate precursor model properties
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-19 18:53'
updated_date: '2026-11-19 18:54'
labels: []
dependencies: []
ordinal: 136000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare two fixed-actor precursor evaluations against the same DSM and constant-actor baselines, preserving the existing model-properties analysis and layout.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 New script accepts mean and candidate run directories and produces the four-panel comparison with existing baseline and analysis conventions.
- [ ] #2 Mean profiles are solid blue with circles; candidate profiles are dashed blue with circles; candidate histogram is unfilled with blue outline and cross-hatching.
- [ ] #3 Tests cover plotting styles, command-line output, and invalid inputs.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse precursor endpoint averaging, histogram pooling, and the shared four-panel layout.
2. Add a two-directory CLI and comparison figure with the requested mean/candidate styles, retaining baseline defaults and output controls.
3. Add focused tests, run related tests, and generate and inspect a plot from the supplied example runs.
<!-- SECTION:PLAN:END -->
