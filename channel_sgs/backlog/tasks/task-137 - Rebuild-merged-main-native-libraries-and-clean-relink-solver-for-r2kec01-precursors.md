---
id: TASK-137
title: >-
  Rebuild merged-main native libraries and clean-relink solver for r2kec01
  precursors
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-19 07:21'
updated_date: '2026-11-19 07:25'
labels: []
dependencies: []
type: chore
ordinal: 134000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User approved native rebuild and preferred clean canonical solver rebuild after merging cma-development at a1917a4. Build only on debug-gpu; do not prepare or launch precursors.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Native and adapter archives are rebuilt from merged main with the TXE1 profile
- [x] #2 Canonical solver is clean-rebuilt and linked against those archives, with dependency and CUDA image inspection recorded
- [x] #3 Logs and before/after identities are retained; no solver or GPU test is run
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Check active runs and local build paths. 2. Submit CPU-only debug-gpu build: configure native-txe1, clean-build native archives, vclean and rebuild canonical solver. 3. Inspect dependencies and CUDA images, retain logs and hashes, report results without running solver.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Submitted build-only debug-gpu job 6281110 on d-7-1-2 (4 CPUs, 16 GiB, 30 minutes, no GPU requested). Rebuild script artifacts/task137/build.sh; evidence artifacts/task137/build-6281110/. Before executable and native archive bytes retained there. No active Slurm jobs or checkout symlinks found before submission.

Build-only debug-gpu job 6281110 completed exit 0 in 2m35s, peak batch RSS 1836416K. Clean native-txe1 archives, solver/common vclean, full default solver build and static relink succeeded. ldd resolved all dependencies; CUDA ELF/PTX images target sm_70; final hashes rechecked successfully. Compiler warnings retained in logs (OpenSSL deprecations and internal-linkage fields among them); no build errors. Build HEAD 74a569f differs from merge a1917a4 only by Backlog task creation; no runtime/build source changed. No solver/GPU test or precursor preparation/execution performed. Prior executable and archive bytes preserved under artifacts/task137/build-6281110/before/. Solver SHA256 66e0b73371ff66fb63fce26842b22608ed4c525456659d9eaec01f50edb2ef45.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Rebuilt merged-main native/adapter archives in build/native-txe1 and clean-rebuilt/relinked canonical charles/src/BFM_RL_HC_TEST/charles_ig_gpu.exe in debug-gpu job 6281110 (COMPLETED, exit 0). Dependency resolution, sm_70 ELF/PTX inspection and final SHA256 verification passed. Logs, hashes and prior binary bytes retained in artifacts/task137/build-6281110/. No solver or GPU execution.
<!-- SECTION:FINAL_SUMMARY:END -->
