---
id: TASK-078
title: Run merged-main CUDA-linked regression fixtures
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-09 09:20'
labels: []
dependencies: []
ordinal: 77000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User explicitly requests the 224 CUDA-linked fixture tests skipped during TASK-075 CPU validation. Use original merged checkout and pinned TXE1 toolchain; preserve sibling worktree, shared .venv, canonical artifacts and historical runs. No real CharLES execution, training, config changes or pushes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Fixture binaries built and hashed using original native build and pinned toolchain without changing canonical executable or libraries
- [ ] #2 Exact 224 previously skipped cases executed in a one-V100 GPU allocation with explicit executable settings and aggregate results
- [ ] #3 Results, skips or failures, cleanup and remaining real-solver approval boundary recorded
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect docs, job/build state and recorded skipped node IDs. 2. Build five fixture executables in CPU-only debug-gpu allocation; verify original artifact hashes. 3. Request separate one-Volta GPU batch allocation; preserve Slurm GPU selection; execute exact 224 IDs with maxfail=0 and passing-temp cleanup. 4. Archive evidence and owned scratch, report results; no automatic fixes or reruns.
<!-- SECTION:PLAN:END -->
