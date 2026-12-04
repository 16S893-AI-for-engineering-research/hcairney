---
id: TASK-108
title: Rebuild CharLES and prepare fresh-process Re550 magnitude CMA config
status: Done
assignee:
  - '@pi'
created_date: '2026-11-14 20:45'
updated_date: '2026-11-14 20:59'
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
- [x] #1 Native libraries and canonical CharLES clean-build successfully with retained build evidence.
- [x] #2 New configuration preserves baseline settings except fresh-process mode, new ID/output path and rebuilt solver command.
- [x] #3 Configuration validates without training execution and original configuration/run remain unchanged.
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

User-requested naming amendment after completion: output directory is now runs/cma-R550-mag03-fp, campaign ID unchanged. Shortened images/velocity_zmid to images/vel, forces/force_all to forces/all, and cprobes_ig/{uvwp,stress} to probes/{uvwp,stress}; all other solver input settings remain byte-equivalent after those replacements. Read-only CPU allocation validated all eight worker payloads and real inputs; conservative path lengths including reserve are234,234,235,237 bytes (<240). Evidence build/task108/path-update-validation.json and path-update-job.txt supersedes prior path/input-copy claims. Original config/run hashes still pass. No solver execution or new run directory.

User reversed the naming amendment to preserve analysis-script compatibility. Restored output directory runs/mag03-fp and all original diagnostic prefixes: forces/force_all, images/velocity_zmid, cprobes_ig/uvwp, cprobes_ig/stress. cmp confirms solver input exactly matches baseline again; README restored accordingly. This restores the configuration validated in job6252601; path-update-validation.json is historical only. Campaign ID and fresh_process mode unchanged. No training launched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Clean-built native-txe1 archives and canonical CharLES, with explicit linkage retained in build/task108/build.log and final hashes in after.sha256. Added fresh-process config/README/exact copied solver input under configs/cma_Re550_level0_11bins_magnitude_sigma3em1_warmup250k_fresh_process, ID cma-Re550-L0-11bins-mag03-w250k-fresh, output runs/mag03-fp (short native-safe path). CPU-only validation job6252601 COMPLETED0:0: real inputs, eight worker payloads/native paths, process budgets, exact baseline comparisons and original hashes pass. Build job6252571 compiled successfully but ended at a corrected validation-helper error; no rebuild was needed. No training/solver/GPU execution or new run output directory. Later launch must bind/validate actual nodes and devices.
<!-- SECTION:FINAL_SUMMARY:END -->
