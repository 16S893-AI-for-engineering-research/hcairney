---
id: TASK-099
title: Plot per-rollout CMA coefficient histograms
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-13 07:28'
updated_date: '2026-11-13 07:28'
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
- [ ] #1 Script accepts a run directory and writes one histogram per available rollout under each segment histograms/worker directory.
- [ ] #2 Relative frequencies use all sampled values; shared full-range x limits support command-line overrides and y limits adapt per rollout.
- [ ] #3 Frames have fixed dimensions and plotting-area placement, consistent y decimal precision, and short generation/worker titles.
- [ ] #4 Tests cover records, missing statistics, normalization, layout, and CLI output; usage is documented.
<!-- AC:END -->
