---
id: TASK-087
title: Prevent CMA workers inheriting controller CPU binding
status: To Do
assignee: []
created_date: '2026-11-11 12:17'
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
