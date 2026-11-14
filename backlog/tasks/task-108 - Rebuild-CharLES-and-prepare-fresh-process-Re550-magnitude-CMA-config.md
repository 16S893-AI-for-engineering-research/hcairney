---
id: TASK-108
title: Rebuild CharLES and prepare fresh-process Re550 magnitude CMA config
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-14 20:45'
updated_date: '2026-11-14 20:52'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect original campaign/config and build paths; retain original identities and check active jobs.
2. Clean-build native-txe1 and canonical CharLES in default_group/debug-gpu with 4 CPUs/16GiB/no GPU/30 minutes; retain commands, logs and hashes.
3. Copy baseline config/input into a new fresh_process config with a distinct ID and output path; document process/output semantics.
4. Validate parsed settings and input availability in the build allocation without solver execution; compare baseline and originals, then report evidence.

5. The build allocation completed compilation/link/ELF inspections but hit a validation-helper KeyError (missing execution field). Correct only that helper and run read-only validation in a separate CPU-only default_group/debug-gpu allocation; do not rebuild or execute the solver.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original campaign settings inspected. New config differs only in campaign ID/output directory and evaluation.mode; solver input copied exactly. Output path shortened to runs/mag03-fp to satisfy native output path limits under fresh evaluation directories. Original executable retained in build/task108/charles-before.exe; original config/run hashes retained. No active user jobs found. Build-only script and read-only validation prepared in build/task108.

Native and canonical solver clean-build/link succeeded in job6252571, 4 CPUs/16GiB/noGPU,2:34; job overall FAILED1:0 only at the later helper KeyError. Both archives and solver hashes retained, ldd has no missing libraries, ELF/PTX target sm_70. Fixed helper launch metadata; read-only job6252601 passed full real-input preparation, eight worker payload/path checks,500000-step per-process budgets, baseline config normalization/input-byte equality and retained campaign input identities. Original config files and campaign.json hashes unchanged; no new run directory or solver/GPU execution. Evidence: build/task108/{build.log,after.sha256,ldd.txt,elf.txt,ptx.txt,config-validation.json,config-validation-final.log,originals-check.txt,accounting.txt}. Rebuilt executable SHA2569187ddb43a9bab9c68192154a170042c918610670c3aafd0544fc144559d70d5. Four-node allocation/device checks remain deferred to future submission, not claimed here.
<!-- SECTION:NOTES:END -->
