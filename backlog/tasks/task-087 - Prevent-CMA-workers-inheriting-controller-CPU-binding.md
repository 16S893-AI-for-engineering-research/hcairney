---
id: TASK-087
title: Prevent CMA workers inheriting controller CPU binding
status: In Progress
assignee:
  - '@codex'
created_date: '2026-11-11 12:17'
updated_date: '2026-11-11 12:18'
labels: []
dependencies: []
type: bug
ordinal: 84000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Job 6214991 failed before MPI: worker w0 requested nine CPUs but entry.json recorded affinity [0,40] and inherited SLURM_CPU_BIND=quiet,mask_cpu:10000000001 from the one-CPU controller.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Worker step commands explicitly select their own CPU binding instead of inheriting the controller mask.
- [ ] #2 Regression tests cover the binding option and existing Slurm execution tests pass.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a regression assertion for explicit worker CPU binding with an inherited controller mask. 2. Set worker srun CPU binding to cores without weakening worker checks. 3. Run Slurm regression tests; report that live cluster confirmation requires resubmission.
<!-- SECTION:PLAN:END -->
