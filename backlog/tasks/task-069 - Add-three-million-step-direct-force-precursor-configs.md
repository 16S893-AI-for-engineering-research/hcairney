---
id: TASK-069
title: Add three-million-step direct-force precursor configs
status: Done
assignee:
  - '@pi'
created_date: '2026-11-08 07:28'
updated_date: '2026-11-08 07:30'
labels: []
dependencies: []
ordinal: 72000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User wants four new longer precursors retaining the original direct-force cases and initial flows, and an assessment of resource limits. Configuration only; no preparation or submission.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Four independent new config pairs retain original inputs and use 500000 settling plus five 500000-step windows.
- [x] #2 Read-only validation checks the configs and resource-limit recommendations against available evidence; original configs and runs remain unchanged.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect existing run timing, storage and resource checks. 2. Add four independently named 3M config pairs, preserving initial flows and documenting limit choices. 3. Validate without preparing or launching runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added four _txe1_3m config pairs only. Read-only .venv Python checks passed: load_config, original inputs/memory/limits unchanged, exact solver-input equality except endpoint comment, original restart metadata retained, STEP 2000000 -> 5000000, distinct absent output roots, path ceilings. Existing measured runtimes project to 4.40-4.42 h level1 and 13.87-13.88 h level2 at 3M. Existing diagnostic reservation formula projects about 0.458 GiB level1 and 0.928 GiB level2; memory buffers unchanged. Kept 24 h, 16 GiB host/GPU and 4 GiB output caps. Existing minimal Slurm launcher already requests 25 h. Estimates assume similar hardware/performance, not runtime guarantees. git diff --check passed; original files/runs untouched; no preparation or launch.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Created four independent 3M-step direct-force precursor pairs with 500k settling and five 500k windows, retaining the original initial conditions. Read-only configuration, restart endpoint and output-budget checks passed. Existing limits remain sufficient based on completed-run evidence; nothing prepared or submitted.
<!-- SECTION:FINAL_SUMMARY:END -->
