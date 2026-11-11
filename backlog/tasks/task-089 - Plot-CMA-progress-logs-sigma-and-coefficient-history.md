---
id: TASK-089
title: 'Plot CMA progress logs, sigma, and coefficient history'
status: To Do
assignee: []
created_date: '2026-11-11 17:40'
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
