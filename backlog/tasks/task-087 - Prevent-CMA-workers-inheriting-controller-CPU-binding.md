---
id: TASK-087
title: Prevent CMA workers inheriting controller CPU binding
status: Done
assignee:
  - '@codex'
created_date: '2026-11-11 12:17'
updated_date: '2026-12-04 12:19'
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
- [x] #2 Regression tests cover the binding option and existing Slurm execution tests pass.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a regression assertion for explicit worker CPU binding with an inherited controller mask. 2. Set worker srun CPU binding to cores without weakening worker checks. 3. Run Slurm regression tests; report that live cluster confirmation requires resubmission.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added --cpu-bind=cores to worker srun commands, keeping the affinity safety check intact. Regression was observed failing before the fix and all 16 execution tests pass afterward. Broader Slurm suite: 114 passed, 11 failed, 9 skipped; failing campaign fixture solver.log shows ConnectionRefusedError connecting to its controller, so broad verification remains blocked. Live cluster launch not run. User modifications to submission script and configs were preserved.

Closeout verification (2026-12-04): Slurm job 6388001 ran `tests/test_cma_slurm*.py` on one CPU-only debug-gpu node (d-7-3-1). Result: 125 passed, 9 skipped (opt-in MPI shutdown), zero failures; Slurm exit 0:0. Evidence: `artifacts/task087/regression-6388001.log` and `artifacts/task087/regression-6388001.xml`. The 11 previous campaign failures did not recur.

Live confirmation: four-node training job 6272611 recorded nine requested CPUs and a worker-specific binding covering logical CPUs 0–8 and 40–48 for w0, instead of the controller mask covering only 0 and 40. Evidence: `runs/r2ke-c01/segments/20261117T171429Z-27850ddd07b1/workers/w0/evaluation-000012/entry.json`.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
CMA worker steps explicitly request `--cpu-bind=cores` rather than inheriting the controller mask. The CPU-affinity safety check remains enabled. The Slurm regression suite passed (125 passed, 9 opt-in skips; job 6388001), and four-node training job 6272611 confirmed worker-specific binding.
<!-- SECTION:FINAL_SUMMARY:END -->
