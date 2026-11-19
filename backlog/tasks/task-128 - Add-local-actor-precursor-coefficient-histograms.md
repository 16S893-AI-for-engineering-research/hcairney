---
id: TASK-128
title: Add local-actor precursor coefficient histograms
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-17 20:05'
updated_date: '2026-11-19 07:01'
labels: []
dependencies: []
type: feature
ordinal: 126000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Precursor measurement windows need coefficient distributions directly comparable with CMA rollouts. Implement source changes for review only; user prohibits all compilation/linking until review. DSM must remain unaffected.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Local-actor precursor windows save CMA-equivalent sampled clipped coefficient statistics, excluding settling and resetting between windows.
- [ ] #2 Defaults and configurable interval/bin width are validated and budgeted; DSM has no histogram allocation/output.
- [ ] #3 A separate plotting command produces one CMA-style histogram per precursor window.
- [ ] #4 Tests and documentation cover sampling, validation, plotting, and unchanged DSM behavior; native/GPU verification is explicitly deferred until build approval.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add test coverage without invoking compilation. 2. Share bounded GPU coefficient collection between CMA and fixed actor; connect precursor step/window lifecycle and output. 3. Add configuration validation, reservations, completed-run validation and shared plotting. 4. Run pure Python checks only, document native test commands for later, and leave task pending review/build verification.

5. Configure a fresh build/task128-native directory with the TXE1 profile, build native/adapter and GPU fixtures in Slurm, and run host adapter/coefficient plus collection/CMA GPU tests. Record exact logs and results. 6. After native checks, prepare the separate solver rebuild and bounded constant-actor/DSM fresh-run verification.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Source implementation is ready for review: shared bounded CoefficientSampler used by CMA and fixed actor; precursor sampling clocks exclude settling and reset per window; top-level coefficient_stats saved in window summaries; validated defaults/settings, resource reservations and completed-window population checks; separate precursor plot command shares CMA renderer. DSM allocates/saves no histograms. Added native control and CUDA/bridge test coverage but did not compile, link, or execute native tests, per user instruction.

Python-only debug-gpu job 6273350: 345 passed, 7 failed. All seven failures reproduced against original precursor source in baseline job 6273352: three extended-TXE1 config tests expect this checkout solver path rather than existing canonical symlink target, and four untouched CMA analysis tests expect axis limit 0.1 while existing script uses 0.02. Logs: /home/gridsan/hcairney/tmp/precursor-histograms-python-6273350.log and /home/gridsan/hcairney/tmp/precursor-histogram-baseline-6273352.log. New feature/config/plot tests passed. git diff --check passed; synthetic PNG inspected. Temporary test environment uses prebuilt wheels; project .venv untouched. Existing duplicate TASK-122 warning inspected only, not repaired.

Remain In Progress pending user source review and explicit permission to build/link and run native/GPU checks. No solver or native test executables rebuilt or run. Reproduction script: scripts/test-precursor-histograms-python.sh (Python-only explicit test list; supports CHANNEL_SGS_TEST_PYTHON). Next stage after approval: build native tests/adapter, run precursor adapter controls plus collection bridge and CMA coefficient/device tests on debug-gpu, then separately agree any solver rebuild/qualification.

User now explicitly approves rebuilding the native library and running the discussed checks. Begin with an isolated native/adapter build and native/GPU tests; historical solver binaries and existing run directories remain untouched.
<!-- SECTION:NOTES:END -->
