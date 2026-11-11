---
id: TASK-089
title: 'Plot CMA progress logs, sigma, and coefficient history'
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-11 17:40'
updated_date: '2026-11-11 17:41'
labels: []
dependencies: []
ordinal: 86000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Training progress logs contain sigma and candidate coefficient diagnostics absent from the existing error plot. Use those logs to show how the search and coefficient distributions evolve.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Progress logs supply completed generation errors and sigma, with later completed segments taking precedence.
- [ ] #2 Separate coefficient plot averages candidate min/max/mean/std with solid blue mean and mean plus/minus averaged std shading.
- [ ] #3 CLI saves three images and tests cover parsing, plots, and output.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Parse segment or root progress logs, preserving completed-generation precedence and legacy records fallback.
2. Add separate sigma and candidate-averaged coefficient figures and companion output names.
3. Test parsing, missing diagnostics, plot values/shading, and CLI; run against a real log.
<!-- SECTION:PLAN:END -->
