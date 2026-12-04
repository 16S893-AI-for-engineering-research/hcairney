---
id: TASK-079
title: Allow unpinned concurrent CMA GPU-sharing jobs
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-09 09:34'
updated_date: '2026-11-09 09:41'
labels: []
dependencies: []
ordinal: 78000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User moved configs to the original checkout and wants scheduler-selected nodes with all four cases submitted together. Keep solver and outputs in the development checkout; do not submit jobs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Moved configs have no fixed compute-node requirement and, per clarified user request, use the original channel_sgs solver and runs directory without overwriting existing output.
- [x] #2 A minimal one-config Slurm script supports four independent one-GPU submissions and resolves placement from each allocation without changing source configs.
- [x] #3 Static and CPU-only checks cover node substitution and path preservation for all four cases; document resources and approval boundaries.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Update the user-moved original-checkout configs with an allocation placeholder, retaining original solver/output paths as explicitly requested. 2. Add a minimal one-config Slurm script beside the existing precursor script, retaining an allocation-specific config with absolute paths; no separate launcher or CMA code changes. 3. Validate shell syntax, rendering, exclusive output creation and CPU-only preparation for all four cases; document independent submissions without executing jobs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User explicitly clarified use of channel_sgs executable, Python/source and runs output, rather than development solver/output. Changes are confined to requested new benchmark inputs, README and submit script in channel_sgs; no existing executable, library or active-run output changed. bash -n and git diff --check passed. Executed only the inline config renderer with a fake node in temporary development-build scratch for all four cases: resolved config equals source except assigned nodes, paths target original executable/runs, source bytes unchanged, duplicate destination rejected, GPU ordinal/population/step budgets preserved. All four passed prepare_cma_config with original-checkout imports selected explicitly. No Slurm, MPI, GPU or solver execution and no build.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Updated moved configs to use scheduler-assigned node placeholders and added scripts/slurm-cma-minimal-txe1.sh, following the minimal precursor pattern. Each independent job requests one GPU and retains an absolute-path allocation config before srun cma-train. Original executable/output paths retained at user request. Four-case rendering/preparation, no-overwrite, path/source checks, shell syntax and whitespace checks passed; no jobs submitted.
<!-- SECTION:FINAL_SUMMARY:END -->
