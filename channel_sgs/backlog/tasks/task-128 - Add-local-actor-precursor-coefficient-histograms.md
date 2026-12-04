---
id: TASK-128
title: Add local-actor precursor coefficient histograms
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-17 20:05'
updated_date: '2026-11-19 07:11'
labels: []
dependencies: []
type: feature
ordinal: 126000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Precursor measurement windows need coefficient distributions directly comparable with CMA rollouts. Implemented source-first under the user's initial no-build restriction. The user subsequently approved native/GPU verification and the bounded solver rebuild/checks, all on debug-gpu. DSM must remain unaffected.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Local-actor precursor windows save CMA-equivalent sampled clipped coefficient statistics, excluding settling and resetting between windows.
- [x] #2 Defaults and configurable interval/bin width are validated and budgeted; DSM has no histogram allocation/output.
- [x] #3 A separate plotting command produces one CMA-style histogram per precursor window.
- [x] #4 Tests and documentation cover sampling, validation, plotting, and unchanged DSM behavior; native/GPU verification is explicitly deferred until build approval.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add test coverage without invoking compilation. 2. Share bounded GPU coefficient collection between CMA and fixed actor; connect precursor step/window lifecycle and output. 3. Add configuration validation, reservations, completed-run validation and shared plotting. 4. Run pure Python checks only, document native test commands for later, and leave task pending review/build verification.

5. Configure a fresh build/task128-native directory with the TXE1 profile, build native/adapter and GPU fixtures in Slurm, and run host adapter/coefficient plus collection/CMA GPU tests. Record exact logs and results. 6. After native checks, prepare the separate solver rebuild and bounded constant-actor/DSM fresh-run verification.

7. Clean-rebuild this checkout's CharLES against build/task128-native in a debug-gpu CPU allocation; inspect dependencies and record binary/archive hashes. 8. In debug-gpu with one GPU, prepare and execute fresh constant-0.01 actor and DSM cases (5 settling steps, two 7-step windows; actor interval 3/bin width 0.001). Run completed-run checks, independently check histogram totals/reset and constant moments, export two actor plots and confirm DSM absence. Preserve logs and report limits.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Source implementation is ready for review: shared bounded CoefficientSampler used by CMA and fixed actor; precursor sampling clocks exclude settling and reset per window; top-level coefficient_stats saved in window summaries; validated defaults/settings, resource reservations and completed-window population checks; separate precursor plot command shares CMA renderer. DSM allocates/saves no histograms. Added native control and CUDA/bridge test coverage but did not compile, link, or execute native tests, per user instruction.

Python-only debug-gpu job 6273350: 345 passed, 7 failed. All seven failures reproduced against original precursor source in baseline job 6273352: three extended-TXE1 config tests expect this checkout solver path rather than existing canonical symlink target, and four untouched CMA analysis tests expect axis limit 0.1 while existing script uses 0.02. Logs: /home/gridsan/hcairney/tmp/precursor-histograms-python-6273350.log and /home/gridsan/hcairney/tmp/precursor-histogram-baseline-6273352.log. New feature/config/plot tests passed. git diff --check passed; synthetic PNG inspected. Temporary test environment uses prebuilt wheels; project .venv untouched. Existing duplicate TASK-122 warning inspected only, not repaired.

Remain In Progress pending user source review and explicit permission to build/link and run native/GPU checks. No solver or native test executables rebuilt or run. Reproduction script: scripts/test-precursor-histograms-python.sh (Python-only explicit test list; supports CHANNEL_SGS_TEST_PYTHON). Next stage after approval: build native tests/adapter, run precursor adapter controls plus collection bridge and CMA coefficient/device tests on debug-gpu, then separately agree any solver rebuild/qualification.

User now explicitly approves rebuilding the native library and running the discussed checks. Begin with an isolated native/adapter build and native/GPU tests; historical solver binaries and existing run directories remain untouched.

Approved native/GPU verification completed in debug-gpu job 6281084 (COMPLETED, exit 0). Fresh isolated build: build/task128-native, TXE1 CUDA12.9 sm70 profile. Built native/adapter archives and collection bridge, CMA coefficient-device, CMA device and CMA bridge fixtures. All 159 selected tests passed with no skips in 39.52s: precursor adapter controls (45), host coefficient arithmetic/cadence (15), collection bridge (27), CMA device/bridge (8), precursor config/stat validation (26), precursor plotting (11), CMA plotting (13), DSM configuration (14). Logs and hashes: artifacts/task128/native-6281084/{allocation,configure,build,tests}.log and sha256.txt. Reproduction: scripts/test-task128-native.sh; used CHANNEL_SGS_TEST_PYTHON=/home/gridsan/hcairney/tmp/sgs-histogram-review-venv/bin/python. No solver executable rebuilt/relinked or executed; fresh constant-actor/DSM solver check remains pending.

User explicitly approves solver rebuild/relink and the short constant-actor/DSM solver checks, requiring debug-gpu for all jobs. No active Slurm jobs found before build; checkout solver/common directories are local (no symlinks). Historical builds and existing run outputs will remain unchanged.

Solver verification completed after explicit approval, all on default_group/debug-gpu. Build-only job 6281090 clean-rebuilt/relinked this checkout's CharLES against the already-tested build/task128-native archives; native archive hashes stayed unchanged, ldd found no missing dependencies, CUDA ELF/PTX inspection retained. Solver SHA256: eb58831b28800976ca4d6c152d758d7cd7affb36566e7d88d09ee99bee403405. Logs/hashes: artifacts/task128/build-6281090/.

Fresh pair job 6281104 completed successfully (exit 0, 48s). runs/task128-solver-6281104/{actor,dsm}: each advanced 19 accepted steps from STEP 2000000 to 2000019, using five settling steps and two seven-step windows; both normal completed-run/restart checks passed. Actor interval 3/bin width .001: each window sampled exactly two steps and 94208 values (47104 owned cells), counts summed to 94208 in a single bin, mean/min/max 0.009999999776482582, std 0, no clipping-limit counts. Window summaries had identical statistics rather than cumulative totals. Two PNGs generated and visually inspected. DSM had two completed windows, no coefficient_stats, zero histogram resource reservation, no actor/contract artifacts and no histogram output. The comparison checker and tolerances were pinned before execution in manifest.json; comparison.json passed. Logs: artifacts/task128/solver-6281104/. Both solver logs contain only the noted UCX unused-UCX_ROOT environment warning at startup; successful completion was not blocked. No production configs, historical binaries or prior run outputs changed.

Updated docs/precursor.md with the now-approved verification and limits. Reproduction scripts: scripts/build-task128-solver.sh, scripts/slurm-task128-solver.sh and scripts/check_task128_solver.py. Script syntax and git diff --check pass. No feature source fixes were needed. This supersedes the earlier pending-build notes: all task-specific software checks are complete; no physical convergence/long-run validity claim, old-binary DSM trajectory comparison, or real-solver time-varying-actor qualification is made. The previously recorded seven baseline Python failures remain unrelated and were not changed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added CMA-equivalent per-window precursor coefficient histograms, shared bounded native sampling, validation/resource estimates and a separate CMA-style plotting command, with DSM histogram-free. Source-only review boundary was respected until explicit build/run approval. Verified 159 native/GPU/config/plot/DSM tests without skips (debug-gpu job 6281084), clean solver build/relink (6281090), and a fresh 19-step constant-actor/DSM pair (6281104): both completed two windows; actor totals were 2 sampled steps and 94208 cell values per window, float32 0.01 mean and zero spread, with reset and two inspected plots; DSM produced no histogram data/allocation/output. Evidence and reproducible scripts documented in docs/precursor.md. Checks establish bounded software integration, not scientific validity.
<!-- SECTION:FINAL_SUMMARY:END -->
