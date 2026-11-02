---
id: TASK-038
title: Support precursor force and conditional-probe comparison outputs
status: In Progress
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
- [ ] #1 Preparation accepts WRITE_FORCE and CONDITIONAL_PROBE with NAME and NAME= syntax and backslash continuations, preserving non-name settings and the human input.
- [ ] #2 Output names are confined below the managed solver directory; unsafe, malformed and conflicting names fail clearly while other unsupported writers remain rejected.
- [ ] #3 Existing actor, settling/window, collection and instantaneous settings remain unchanged; extra files remain subject to the current output limit.
- [ ] #4 CPU regression tests and precursor documentation cover the supported outputs and their limitations; no solver or GPU launch is performed.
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
<!-- SECTION:NOTES:END -->
