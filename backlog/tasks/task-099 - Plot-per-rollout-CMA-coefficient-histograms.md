---
id: TASK-099
title: Plot per-rollout CMA coefficient histograms
status: Done
assignee:
  - '@pi'
created_date: '2026-11-13 07:28'
updated_date: '2026-11-13 07:32'
labels: []
dependencies: []
ordinal: 95000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Inspect saved rollout coefficient distributions using worker-organized images that can later serve as aligned movie frames, following the existing CMA probe plotting workflow.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script accepts a run directory and writes one histogram per available rollout under each segment histograms/worker directory.
- [x] #2 Relative frequencies use all sampled values; shared full-range x limits support command-line overrides and y limits adapt per rollout.
- [x] #3 Frames have fixed dimensions and plotting-area placement, consistent y decimal precision, and short generation/worker titles.
- [x] #4 Tests cover records, missing statistics, normalization, layout, and CLI output; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Follow the existing probe script CLI and segment/worker output conventions; read available result histograms from records.jsonl.
2. Add tests first for frequency normalization, fixed frame layout, adaptive y limits, and worker output paths.
3. Implement validated record loading, configurable shared x limits, fixed-decimal y labels, and deterministic output names.
4. Document usage and run the new tests plus related plotting regressions.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added scripts/plot_cma_training_histograms.py and README usage. Verified 66 tests across histogram, CMA probe, CMA history, and probe-profile suites. New tests check worker/segment output paths, exact 1440x900 PNG size, full-range shared x defaults, CLI overrides/errors, frequency normalization with unequal-width bins, adaptive y limits, fixed formatting and axes placement, missing statistics and partial final records. Real-run smoke check loaded 216 available rollout histograms from the active L0 sigma0=0.003 run and rendered one in a temporary directory; frequencies summed to 1. No training artifacts were changed. CLI help and git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented per-rollout relative-frequency histogram plotting with worker-organized segment outputs, configurable shared x limits and y decimal precision, adaptive y scales, and aligned fixed-size frames. Documented usage. Verified with 66 plotting tests and a real-record temporary rendering.
<!-- SECTION:FINAL_SUMMARY:END -->
