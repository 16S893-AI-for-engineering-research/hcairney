---
id: TASK-108
title: Rebuild CharLES and prepare fresh-process Re550 magnitude CMA config
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-14 20:45'
updated_date: '2026-11-14 20:48'
labels: []
dependencies: []
ordinal: 106000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User requests current native libraries and canonical CharLES rebuilt, plus a separate fresh-process campaign based on runs/cma-Re550-L0-mag03-w250k. Preserve existing runs and use a new campaign ID/output path. Do not launch training.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Native libraries and canonical CharLES clean-build successfully with retained build evidence.
- [ ] #2 New configuration preserves baseline settings except fresh-process mode, new ID/output path and rebuilt solver command.
- [ ] #3 Configuration validates without training execution and original configuration/run remain unchanged.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect original campaign/config and build paths; retain original identities and check active jobs.
2. Clean-build native-txe1 and canonical CharLES in default_group/debug-gpu with 4 CPUs/16GiB/no GPU/30 minutes; retain commands, logs and hashes.
3. Copy baseline config/input into a new fresh_process config with a distinct ID and output path; document process/output semantics.
4. Validate parsed settings and input availability in the build allocation without solver execution; compare baseline and originals, then report evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original campaign settings inspected. New config differs only in campaign ID/output directory and evaluation.mode; solver input copied exactly. Output path shortened to runs/mag03-fp to satisfy native output path limits under fresh evaluation directories. Original executable retained in build/task108/charles-before.exe; original config/run hashes retained. No active user jobs found. Build-only script and read-only validation prepared in build/task108.
<!-- SECTION:NOTES:END -->
