---
id: TASK-110
title: Plot CMA collection-window stress profiles
status: Done
assignee:
  - '@pi'
created_date: '2026-11-15 00:26'
updated_date: '2026-11-15 00:36'
labels: []
dependencies: []
ordinal: 108000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Velocity plots do not show how molecular, resolved, and modeled stresses contribute to momentum transport. Add worker stress frames normalized by wall force from the matching collection window, including fresh-process runs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Plot molecular, resolved, modeled, total and linear reference with separate signed channel halves
- [x] #2 Normalize using matching campaign collection force samples with scaling and both-wall area handled correctly
- [x] #3 Integrate with analysis and support fresh-process filenames, missing data, and useful errors
- [x] #4 Tests cover stress arithmetic, windows, discovery and plotting
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for stress decomposition and collection windows, then implement a standalone plotter using force normalization already provided by read_utau.
2. Discover continuous and fresh-process probe files, use segment/campaign evaluation settings and worker start steps, and reject mismatched windows or incomplete force sampling.
3. Write comparable frames to segment/stress_profiles/worker and add a separate movie pass so velocity and stress frames are not mixed.
4. Run plotting regressions and a read-only calculation plus temporary-directory rendering using the supplied run.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added standalone stress plotter, separate stress_profiles frames/movie pass, and README usage. Solver header collection gates are checked when present. Focused regression command: .venv/bin/python -m pytest tests/test_plot_cma_training_stress_profiles.py tests/test_cma_analysis.py tests/test_plot_cma_training_probe_profiles.py tests/test_plot_utau_training.py -q: 70 passed. Broader plotting checks: 150 passed, 1 unrelated existing failure in unchanged tests/test_plot_cma_history.py::test_diagnostic_values_and_shading (expects 4 coefficient curves; existing plot produces 3), also reproduced alone. All 208 supplied-run stress profiles, header gates and force windows verified without modifying run data; one frame rendered to a temporary directory and visually inspected. git diff --check and bash -n scripts/cma_analysis.sh passed. No solver or full movie generation run.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented collection-window-normalized molecular, resolved, modeled and total stress profiles with linear reference, signed channel halves, shared axes, fresh-process discovery, and separate worker movies. Verified with 70 focused tests plus all 208 example stress/force windows and a rendered sample; broader checks exposed one unrelated existing history-plot test failure.
<!-- SECTION:FINAL_SUMMARY:END -->
