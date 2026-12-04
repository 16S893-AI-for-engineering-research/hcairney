---
id: TASK-11
title: Complete standalone runner and versioned numerical artifacts
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-07 05:45'
labels: []
milestone: m-1
dependencies:
  - TASK-10
references:
  - implementation_guide.md
  - docs/configuration-schema-v1.md
  - docs/task-9-molecular-transient.md
  - docs/task-10-molecular-steady.md
ordinal: 11000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 5.1–5.2; 8.

Verification needs reproducible fields and failure evidence rather than stdout-only results. Integrate the existing TASK-9 fixed-time and TASK-10 sustained-steady molecular forward-Euler APIs into run_solver without redesigning their numerical, convergence, budget, or transactional state contracts.

Agreed decisions (user-approved planning conversation):
- Use accepted-state output sampling, never output-driven timestep clipping or interpolated states. Separate positive physical-time intervals control history and profiles; face output follows profiles. Allow explicit disabling of periodic output. Always record initial and terminal accepted states, deduplicating coincident records. If one step crosses several scheduled times, emit the accepted state once and advance the schedule beyond it. Store actual accepted-state time and step count. Output schedules are independent of steady observation windows.
- Deliberately extend configuration schema v1 compatibly. Existing configuration-only configurations remain valid for dry-run and are rejected for execution. Executable configurations require explicit numerical controls, budgets, and output settings; no scientific defaults.
- Support zero and analytic laminar cell-average initialization, starting at time zero. Laminar initialization is the exact continuum polynomial cell average, not necessarily a discrete equilibrium. Profile-file import, interpolation, and restart are out of scope; this explicitly defers the profile-file-provenance handoff mentioned in TASK-9.
- Adopt channel_history.csv, channel_profiles.csv, channel_faces.csv, channel_final_profile.csv, and channel_metadata.json with a documented numerical-artifact schema v1. Specify exact columns/keys, schema linkage, units, locations, unavailable/not-applicable conventions, and round-trip-safe double serialization. Do not fabricate diagnostics or imply future closure capabilities exist.
- Never overwrite existing outputs. An existing directory is usable only when none of the reserved artifact paths exist; never truncate an existing artifact. Invalid configuration produces stderr/nonzero exit without creating run outputs. Numerical failure or budget exhaustion preserves last-accepted-state artifacts and available diagnostics.
- Distinguish requested-solve success, sustained steady convergence, and artifact-writing completion. Fixed-time success is not equilibrium certification. Missing/incomplete terminal metadata marks an incomplete run; failed or incomplete runs are invalid for equilibrium use. I/O failures return nonzero and may leave partial artifacts; complete failure artifacts cannot be guaranteed after an I/O failure.
- Record build-source revision and dirty status, not the checkout at execution time; document capture timing, dirty semantics, and compiler/build settings, with explicit unknown provenance outside Git. Custom signal-to-artifact handling is out of scope.

No remaining product/numerical decision blocker was identified in this discussion. Concrete schema tables and operational details must be documented as part of implementation, consistent with these decisions.

Scope guard: preserve the guide contracts and this milestone gate. TASK-12 owns broader refinement and tolerance calibration; later tasks own nonlinear/implicit production capabilities. Focused tests establish software behavior, not physical-model validation. This update authorizes planning only; no source implementation has begun.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 run_solver executes fixed-time and sustained-steady molecular forward-Euler requests using TASK-9/10 semantics; documented nonzero exit codes distinguish invalid input, failed requested solves, and infrastructure/I/O errors. --help and --output-directory remain supported; --dry-run resolves and validates without advancing or creating outputs.
- [x] #2 The strict compatible configuration-v1 extension documents and validates exact mode-specific fields, explicit numerical controls, budgets, and output settings; rejects unknown keys, unsupported modes, and invalid values; preserves old configuration-only inputs for dry-run while rejecting them for execution.
- [x] #3 Executable configurations support zero and exact continuum laminar cell-average initialization at time zero. Profile import and restart remain unsupported and are rejected rather than silently interpreted; laminar initialization is not described as guaranteed discrete equilibrium.
- [x] #4 Accepted-state sampling uses separately configurable positive physical-time history/profile intervals with explicit periodic-disable settings; faces follow profiles. Initial and terminal states are recorded once, crossed deadlines coalesce to one accepted-state record, and every record identifies actual state time and step count.
- [x] #5 Changing or disabling periodic output does not alter accepted solution values, achieved time, solver status, accepted/rejected counts, or steady-convergence evidence in same-build comparisons. Output never clips steps, interpolates states, resets solve budgets, or changes steady observation boundaries.
- [x] #6 The five agreed channel_* artifacts conform to documented numerical-artifact schema v1, with exact CSV columns/JSON keys, schema linkage, cell-average versus point and cell versus face declarations, units, geometry identifiers, round-trip-safe doubles, and explicit unavailable/not-applicable representations.
- [x] #7 Metadata records the resolved configuration including CLI overrides, fixed scales/conventions, configured and consumed budgets, achieved time, convergence evidence, status/failure reason, build-source revision/dirty status and compiler/build settings. Unknown provenance is explicit and runtime checkout state is not substituted for build provenance.
- [x] #8 No existing reserved artifact is overwritten or truncated. Before starting a run, existing-directory conflicts are rejected; existing directories without reserved artifacts are allowed. Invalid configuration creates no run outputs, and output creation/write/finalization failures produce nonzero exit without claiming artifact completion.
- [x] #9 Numerical failure and exhausted budgets retain the last accepted state and available diagnostics in artifacts. Terminal metadata separately identifies requested-solve success, steady convergence, and artifact completion; fixed-time success alone does not certify equilibrium. Failed runs and runs with absent/incomplete terminal metadata are explicitly invalid for equilibrium use.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Configuration and artifact/runner documentation includes exact schemas, cadence edge cases, no-overwrite rules, exit codes, completion/failure interpretation, provenance semantics, and explicit scope exclusions; relevant guide and TASK-9/10 handoff text is reconciled.
- [x] #2 Focused automated parser, scheduler, writer, and end-to-end CLI tests cover acceptance criteria, including old-v1 dry-run compatibility, both solve modes and initializations, cadence independence, failure/budget artifacts, missing diagnostics, output conflicts, and I/O failure handling.
- [x] #3 Relevant CTest suites and CLI integration tests pass in Debug and Release; reproducible commands and actual results are recorded in task implementation notes, with acceptance criteria checked only against objective evidence.
- [x] #4 Runnable fixed-time and steady example configurations use explicit provisional software-verification controls and document how to inspect artifacts; examples make no calibrated-tolerance, mesh-adequacy, equilibrium-from-fixed-time, or physical-validation claim.
- [x] #5 The implementation plan reflects the delivered solution and final handoff records schema compatibility, limitations, and TASK-12 refinement/calibration ownership without claiming deferred functionality.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Document the compatible configuration-v1 molecular execution extension and numerical-artifact v1 schema in docs/numerical-artifacts-v1.md; reconcile configuration, guide and TASK-9/10 handoffs with no profile import/restart.
2. Extend strict parsing and resolved serialization for explicit forward-Euler controls, fixed-time/steady budgets, zero/laminar initialization and positive-or-null output intervals; test legacy and executable round trips and invalid fields.
3. Implement and test the pure AcceptedStateSchedule filter: accepted-state-only deadlines, coalescing, terminal deduplication, disabled cadence and O(1) floating-point overflow/non-progress handling.
4. Implement exclusive artifact creation, max_digits10 CSVs, missing diagnostics, terminal-last metadata and build-time CMake provenance; test preservation/conflicts, unknown Git provenance and real file-size-limit I/O failures.
5. Integrate tools/Runner.cpp with unchanged TASK-9/10 APIs and read-only observers; validate geometry/initialization before creating output, preserve global solver accounting and report exits 0/2/3/4.
6. Exercise end-to-end CLI behavior, independent one-cell Euler expectation, both initializations/modes, cadence identity, failure/budget artifacts, exact schemas and CLI overrides.
7. Provide runnable provisional fixed-time/steady examples and artifact inspection guidance; run Debug/Release CTest plus a testing-disabled standalone build; record objective evidence and hand off refinement/calibration to TASK-12.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning-only update: user approved accepted-state sampling, zero/laminar initialization without profile import, compatible configuration-v1 extension, no overwrite, and the operational defaults recorded above. Removed the resolved decision-needed label. Task remains To Do; no source changes, implementation, verification runs, or checklist completion are claimed.

Implementation started after user authorization. Existing seven-step plan retained; using existing solver observers and initialization helpers, with focused test-first slices and Debug/Release checks.

Baseline TASK-10 Debug CTest: 10/10 passed. Red CLI test initially rejected execution cadence; implemented compatible parser extension, then real runner/artifacts. Expanded invalid-input test exposed missing mode incorrectly returning infrastructure exit; fixed required-string validation. Current Debug suite passes 12/12, including exact one-cell Euler expectation, cadence identity in both modes, numerical/budget artifacts, missing diagnostics, no-overwrite and real RLIMIT_FSIZE finalization failure. Added GCC<9 filesystem link support for host GCC 8.5.

Final verification commands and results (GCC 8.5.0, system nlohmann_json 3.6.1; CTest integration Python 3.13.13):
- cmake -S . -B build/task-11-debug -DCMAKE_BUILD_TYPE=Debug -DCHANNEL_RANS_BUILD_PYTHON=OFF; cmake --build build/task-11-debug -j4; ctest --test-dir build/task-11-debug --output-on-failure: 12/12 passed after final changes.
- cmake -S . -B build/task-11-release -DCMAKE_BUILD_TYPE=Release -DCHANNEL_RANS_BUILD_PYTHON=OFF; cmake --build build/task-11-release -j4; ctest --test-dir build/task-11-release --output-on-failure: 12/12 passed after final changes.
- cmake -S . -B build/task-11-standalone -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF -DCHANNEL_RANS_BUILD_PYTHON=OFF; cmake --build build/task-11-standalone -j4: passed with no Python discovery. Testing-enabled builds now use a standard-library-only Python interpreter for CLI tests, not Python bindings/runtime.
- git diff --check: passed.

Evidence mapping: AC1–3: existing help/CLI tests, parser round trips/missing controls, old dry-run compatibility, mode/init/import rejection, independent one-cell ODE final value and laminar exact 1/3 initial average. AC4–5: schedule test boundaries/coalescing/overflow and integration dense/sparse/off comparisons of every terminal metadata field except output configuration, plus byte-identical final CSVs in both modes; split history/profile cadence and face alignment. AC6–7: exact CSV/terminal JSON key assertions, fixed-unit metadata regression, CLI override assertion, generated build header equals executed metadata outside Git, capture-script test outside Git returns null provenance. AC8–9: each reserved filename, directories/dangling symlinks, existing clean directory and creation conflict; invalid configs create nothing; attempt/time budgets, initial/candidate numerical failures, unavailable diagnostics and preserved state; real CSV and metadata finalization failures return 3 with absent/invalid terminal metadata.

Refinement after review: a subnormal cadence can overflow the deadline index while still crossing deadlines at every accepted time. Added a failing schedule test, then changed fallback to nextafter rather than disabling dense output; final Debug/Release tests pass. CMake provenance capture runs at build time, not configure or runtime; dirty includes normal tracked/untracked Git status and ignored files remain ignored. CSV completion precedes terminal metadata; no durability/fsync or signal recovery guarantee is claimed.

Documentation/manual handoff reviewed: docs/numerical-artifacts-v1.md specifies exact field sets, schemas, units/locations, cadence, exit/completion rules, build provenance and exclusions; README and TASK-9/10/guide are reconciled. Both checked-in molecular examples execute successfully in the integration suite with explicit provisional settings. Configuration v1 remains compatible for old dry-run inputs; no import/restart, new integrator, nonlinear closure or Python solver binding was added. TASK-12 retains continuum refinement, mesh adequacy and tolerance calibration; tests establish focused software/numerical behavior, not physical-model validity. Optional Python binding suites were not rerun because no binding behavior changed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented molecular fixed-time and sustained-steady run_solver execution using unchanged TASK-9/10 numerical contracts. Added compatible strict configuration-v1 controls, zero/analytic-laminar initialization, independent accepted-state sampling, five documented numerical-artifact-v1 outputs, exclusive no-overwrite creation, explicit failure/completion/equilibrium flags, and build-time Git/compiler provenance. Added focused parser/scheduler and real CLI/artifact tests plus provisional runnable examples and reconciled documentation. Final Debug and Release CTest both pass 12/12; testing-disabled standalone Release build and git diff --check pass. Existing configuration-only inputs remain dry-run compatible. Profile import/restart, nonlinear/implicit methods and physical validation remain excluded; TASK-12 owns refinement/calibration.
<!-- SECTION:FINAL_SUMMARY:END -->
