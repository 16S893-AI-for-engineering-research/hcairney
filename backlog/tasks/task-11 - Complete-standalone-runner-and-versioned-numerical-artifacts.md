---
id: TASK-11
title: Complete standalone runner and versioned numerical artifacts
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-07 05:37'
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
- [ ] #1 run_solver executes fixed-time and sustained-steady molecular forward-Euler requests using TASK-9/10 semantics; documented nonzero exit codes distinguish invalid input, failed requested solves, and infrastructure/I/O errors. --help and --output-directory remain supported; --dry-run resolves and validates without advancing or creating outputs.
- [ ] #2 The strict compatible configuration-v1 extension documents and validates exact mode-specific fields, explicit numerical controls, budgets, and output settings; rejects unknown keys, unsupported modes, and invalid values; preserves old configuration-only inputs for dry-run while rejecting them for execution.
- [ ] #3 Executable configurations support zero and exact continuum laminar cell-average initialization at time zero. Profile import and restart remain unsupported and are rejected rather than silently interpreted; laminar initialization is not described as guaranteed discrete equilibrium.
- [ ] #4 Accepted-state sampling uses separately configurable positive physical-time history/profile intervals with explicit periodic-disable settings; faces follow profiles. Initial and terminal states are recorded once, crossed deadlines coalesce to one accepted-state record, and every record identifies actual state time and step count.
- [ ] #5 Changing or disabling periodic output does not alter accepted solution values, achieved time, solver status, accepted/rejected counts, or steady-convergence evidence in same-build comparisons. Output never clips steps, interpolates states, resets solve budgets, or changes steady observation boundaries.
- [ ] #6 The five agreed channel_* artifacts conform to documented numerical-artifact schema v1, with exact CSV columns/JSON keys, schema linkage, cell-average versus point and cell versus face declarations, units, geometry identifiers, round-trip-safe doubles, and explicit unavailable/not-applicable representations.
- [ ] #7 Metadata records the resolved configuration including CLI overrides, fixed scales/conventions, configured and consumed budgets, achieved time, convergence evidence, status/failure reason, build-source revision/dirty status and compiler/build settings. Unknown provenance is explicit and runtime checkout state is not substituted for build provenance.
- [ ] #8 No existing reserved artifact is overwritten or truncated. Before starting a run, existing-directory conflicts are rejected; existing directories without reserved artifacts are allowed. Invalid configuration creates no run outputs, and output creation/write/finalization failures produce nonzero exit without claiming artifact completion.
- [ ] #9 Numerical failure and exhausted budgets retain the last accepted state and available diagnostics in artifacts. Terminal metadata separately identifies requested-solve success, steady convergence, and artifact completion; fixed-time success alone does not certify equilibrium. Failed runs and runs with absent/incomplete terminal metadata are explicitly invalid for equilibrium use.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Configuration and artifact/runner documentation includes exact schemas, cadence edge cases, no-overwrite rules, exit codes, completion/failure interpretation, provenance semantics, and explicit scope exclusions; relevant guide and TASK-9/10 handoff text is reconciled.
- [ ] #2 Focused automated parser, scheduler, writer, and end-to-end CLI tests cover acceptance criteria, including old-v1 dry-run compatibility, both solve modes and initializations, cadence independence, failure/budget artifacts, missing diagnostics, output conflicts, and I/O failure handling.
- [ ] #3 Relevant CTest suites and CLI integration tests pass in Debug and Release; reproducible commands and actual results are recorded in task implementation notes, with acceptance criteria checked only against objective evidence.
- [ ] #4 Runnable fixed-time and steady example configurations use explicit provisional software-verification controls and document how to inspect artifacts; examples make no calibrated-tolerance, mesh-adequacy, equilibrium-from-fixed-time, or physical-validation claim.
- [ ] #5 The implementation plan reflects the delivered solution and final handoff records schema compatibility, limitations, and TASK-12 refinement/calibration ownership without claiming deferred functionality.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Specify the compatible configuration-v1 extension and numerical-artifact v1 contract before implementation: exact mode-specific fields, disabled-cadence representation, columns/keys, schema linkage, units/locations, missing values, laminar-only applicability, exit codes, completion protocol, and build-provenance capture/dirty semantics. Reconcile guide and TASK-9/10 handoffs with the agreed no-import scope.
2. Add focused configuration tests, then extend configuration types, parsing, validation, and resolved serialization. Preserve Phase-0 dry-run inputs, require explicit execution settings, and expose zero/laminar initialization without profile import or restart.
3. Add scheduler tests, then implement a read-only accepted-state sampler independent of solver advancement and steady monitoring. Cover interval boundaries, multiple crossed deadlines, periodic disabling, initial/terminal deduplication, actual times/counts, and non-progressing floating-point schedule arithmetic.
4. Add artifact/provenance tests, then implement versioned serializers and a recorder with round-trip-safe numbers, explicit missing/applicability semantics, build-source provenance, no-overwrite file creation, and terminal completion metadata. Test directory conflicts, preservation of existing files, partial/incomplete outputs, and write/finalization errors.
5. Integrate run_solver with the existing fixed-time and sustained-steady APIs, explicit initial-state construction, and recorder observers. Validate configuration before creating outputs; preserve global solver accounting and convergence semantics; translate solver and infrastructure outcomes to documented CLI exits and last-accepted-state artifacts. Do not add signal handling, restart, or new integrators.
6. Add end-to-end CLI tests for successful fixed-time/steady runs, zero/laminar initialization, dry-run non-mutation, invalid requests, zero/exhausted budgets, numerical failure and unavailable diagnostics, output conflicts, and I/O errors. Compare disabled/sparse/dense cadences in the same build for identical solution, status, counts, time, and steady evidence; parse artifacts against their documented schemas.
7. Supply explicit provisional fixed-time/steady examples and usage documentation. Run relevant Debug and Release CTest/CLI checks, record reproducible evidence and limitations, and hand off broader numerical refinement/calibration to TASK-12. Only then assess AC/DoD completion; this planning update itself changes no source files.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning-only update: user approved accepted-state sampling, zero/laminar initialization without profile import, compatible configuration-v1 extension, no overwrite, and the operational defaults recorded above. Removed the resolved decision-needed label. Task remains To Do; no source changes, implementation, verification runs, or checklist completion are claimed.

Implementation started after user authorization. Existing seven-step plan retained; using existing solver observers and initialization helpers, with focused test-first slices and Debug/Release checks.

Baseline TASK-10 Debug CTest: 10/10 passed. Red CLI test initially rejected execution cadence; implemented compatible parser extension, then real runner/artifacts. Expanded invalid-input test exposed missing mode incorrectly returning infrastructure exit; fixed required-string validation. Current Debug suite passes 12/12, including exact one-cell Euler expectation, cadence identity in both modes, numerical/budget artifacts, missing diagnostics, no-overwrite and real RLIMIT_FSIZE finalization failure. Added GCC<9 filesystem link support for host GCC 8.5.
<!-- SECTION:NOTES:END -->
