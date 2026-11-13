---
id: TASK-087
title: Prevent CMA workers inheriting controller CPU binding
status: In Progress
assignee:
  - '@codex'
created_date: '2026-11-11 12:17'
updated_date: '2026-11-11 12:20'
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
- [x] #1 Worker step commands explicitly select their own CPU binding instead of inheriting the controller mask.
- [ ] #2 Regression tests cover the binding option and existing Slurm execution tests pass.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a regression assertion for explicit worker CPU binding with an inherited controller mask. 2. Set worker srun CPU binding to cores without weakening worker checks. 3. Run Slurm regression tests; report that live cluster confirmation requires resubmission.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added --cpu-bind=cores to worker srun commands, keeping the affinity safety check intact. Regression was observed failing before the fix and all 16 execution tests pass afterward. Broader Slurm suite: 114 passed, 11 failed, 9 skipped; failing campaign fixture solver.log shows ConnectionRefusedError connecting to its controller, so broad verification remains blocked. Live cluster launch not run. User modifications to submission script and configs were preserved.
<!-- SECTION:NOTES:END -->
