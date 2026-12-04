---
id: TASK-038
title: Support precursor force and conditional-probe comparison outputs
status: Done
assignee:
  - '@pi'
created_date: '2026-11-02 06:01'
updated_date: '2026-11-02 06:05'
labels: []
dependencies: []
ordinal: 41000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The Re550 precursor needs ordinary wall-force history and velocity-profile probes for sanity checks alongside, but independent of, cumulative and instantaneous diagnostics. Preparation currently rejects WRITE_FORCE and does not manage CONDITIONAL_PROBE paths. User approved implementation and CPU tests only, with no solver/GPU launch.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Preparation accepts WRITE_FORCE and CONDITIONAL_PROBE with NAME and NAME= syntax and backslash continuations, preserving non-name settings and the human input.
- [x] #2 Output names are confined below the managed solver directory; unsafe, malformed and conflicting names fail clearly while other unsupported writers remain rejected.
- [x] #3 Existing actor, settling/window, collection and instantaneous settings remain unchanged; extra files remain subject to the current output limit.
- [x] #4 CPU regression tests and precursor documentation cover the supported outputs and their limitations; no solver or GPU launch is performed.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect solver parsing/output conventions and run baseline precursor CPU tests.
2. Add failing preparation tests for named force/probe outputs, continuations and path conflicts.
3. Implement confined name rewriting without changing measurement settings or source input.
4. Add regression coverage and document outputs/resource limits; run CPU tests and review changes. No solver/GPU execution.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented managed comparison outputs under solver/diagnostics, joining continuations and rewriting only NAME. Added invalid/duplicate/moment-family conflict checks and documentation. Baseline precursor suite: 43 passed. New force/probe test first failed on unsupported WRITE_FORCE; moment-collision tests first failed before guard. Expanded CPU run initially: 167 passed, 39 failed because Python sqlite3 loaded system libstdc++ lacking CXXABI_1.3.15 (outside changed code); checking with existing Miniforge libraries via command-local LD_LIBRARY_PATH, without changing installed libraries.

Final evidence: command-local LD_LIBRARY_PATH=/home/hcairney/miniforge3/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH} .venv/bin/python -m pytest tests/test_precursor.py tests/test_precursor_check.py tests/test_precursor_native.py tests/test_instantaneous_precursor.py tests/test_collection_diagnostic.py tests/test_collection_diagnostic_native.py tests/test_instantaneous_diagnostic.py tests/test_instantaneous_diagnostic_native.py tests/test_live_run.py -q: 206 passed. AC1: syntax/continuation and source-byte preservation tests. AC2: unsafe/malformed/duplicate/moment-family tests and unsupported-writer regression. AC3: baseline-versus-extra outputs compares actor bytes/hash, collection/contract files, schedule (path-normalized), source/endpoints and workflow diagnostic settings; output_bytes includes added file, limits unchanged. AC4: docs/precursor.md updated, diff check clean; all verification CPU-only. Read-only load_config/_human_input against current Re550 files accepted both commands and source STEP 2000000 -> final 3000000, without creating a prepared root. Human configs unchanged. Dedicated solver/diagnostics namespace avoids collisions with managed files; literal names deliberately limited to letters/digits/_/- and slash components. No actual CFD output-production or numerical-equivalence claim, no solver/GPU run or GPU query. No task-specific DoD items.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added confined WRITE_FORCE and CONDITIONAL_PROBE comparison outputs, supporting equals syntax and continued input lines while preserving original input and measurement settings. Added path/name collision validation, CPU regression coverage, and precursor documentation. Verified with 206 CPU tests and read-only validation of the current Re550 human input. Tests needed command-local Miniforge library selection to resolve an existing sqlite3/system-libstdc++ mismatch. Solver execution and numerical equivalence remain untested and require separate approval.
<!-- SECTION:FINAL_SUMMARY:END -->
