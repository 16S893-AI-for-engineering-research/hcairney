---
id: TASK-068
title: Add four direct-force precursor config pairs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-07 22:45'
labels: []
dependencies: []
ordinal: 71000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User wants four independent precursor configurations based on the TXE1 level2 DSM actor precursor, covering the level1/level2 and width 0.1/0.2 direct-force test cases. Config files only: no preparation or launch is authorized.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Four config pairs cover level1/level2 and direct-force widths 0.1/0.2 with mesh-consistent inputs and unique run directories.
- [ ] #2 Retain the baseline fixed actor, diagnostics and measurement step counts; verify configs without preparation or launch.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect baseline and four direct-force cases plus level-specific inputs. 2. Create four config pairs with independent outputs. 3. Run read-only configuration checks and review differences.
<!-- SECTION:PLAN:END -->
