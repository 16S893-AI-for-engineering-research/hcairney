---
id: TASK-089
title: 'Plot CMA progress logs, sigma, and coefficient history'
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-11 17:40'
updated_date: '2026-11-11 17:43'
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
- [x] #1 Progress logs supply completed generation errors and sigma, with later completed segments taking precedence.
- [x] #2 Separate coefficient plot averages candidate min/max/mean/std with solid blue mean and mean plus/minus averaged std shading.
- [x] #3 CLI saves three images and tests cover parsing, plots, and output.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Parse segment or root progress logs, preserving completed-generation precedence and legacy records fallback.
2. Add separate sigma and candidate-averaged coefficient figures and companion output names.
3. Test parsing, missing diagnostics, plot values/shading, and CLI; run against a real log.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified 32 tests with .venv/bin/python -m pytest tests/test_plot_cma_history.py tests/test_cma_progress.py -q. Real run cma-Re550-L0-11bins-sigma0-0p01 produced three images in a temporary directory for 19 completed generations. git diff --check passed. Root progress.log takes precedence over segment logs; legacy JSON records remain a fallback only when no logs exist. Missing candidate statistics produce gaps rather than partial-population averages.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Updated the CMA plotter to read progress logs and save separate error, sigma, and candidate-averaged coefficient histories with mean ± averaged std shading. Verified with 32 tests and a real 19-generation run.
<!-- SECTION:FINAL_SUMMARY:END -->
