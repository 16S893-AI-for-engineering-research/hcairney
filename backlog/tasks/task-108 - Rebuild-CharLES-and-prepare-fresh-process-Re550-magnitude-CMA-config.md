---
id: TASK-108
title: Rebuild CharLES and prepare fresh-process Re550 magnitude CMA config
status: To Do
assignee:
  - '@pi'
created_date: '2026-11-14 20:45'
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
