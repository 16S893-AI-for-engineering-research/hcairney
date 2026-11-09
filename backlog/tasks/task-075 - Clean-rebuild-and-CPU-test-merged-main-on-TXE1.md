---
id: TASK-075
title: Clean-rebuild and CPU-test merged main on TXE1
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-09 08:08'
labels: []
dependencies: []
ordinal: 76000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User authorizes rebuilding original checkout after merge 2e30099, overriding development-only build restriction for this work. Preserve sibling worktree, shared environment and historical runs. No solver execution, GPU tests, training or pushes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Existing canonical artifacts and build settings are backed up with verified hashes before cleaning
- [ ] #2 Merged native libraries and canonical solver are clean-built with documented TXE1 settings and inspected
- [ ] #3 CPU regression results, skips and remaining approval-gated checks are recorded
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect Git, paths, imports and jobs. 2. Back up artifacts and settings outside checkout. 3. Clean-build in CPU-only debug-gpu allocation. 4. Configure CPU test fixtures and run regressions, stopping on failures. 5. Record build identity and remaining checks.
<!-- SECTION:PLAN:END -->
