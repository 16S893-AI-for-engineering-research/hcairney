---
id: TASK-28
title: 'Define owned evaluation, realization and cell record schemas'
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 02:01'
labels: []
milestone: m-4
dependencies:
  - TASK-25
  - TASK-26
references:
  - implementation_guide.md
ordinal: 28000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4; 6.7–6.8.

Define the owned in-memory result records and their persisted evidence format between solver output and future replay. Transient states and incomplete evaluations must never masquerade as terminal replay. Live replay is primarily in memory; saving evaluation evidence does not imply disk-backed sampling.

Agreed decisions:
- Persist first: save and validate a complete evaluation before it can be admitted as one group to in-memory replay. Persistence failure must not allow admission.
- A realization identifies a prescribed physical problem/forcing field; an attempt identifies one solver invocation on it. Use distinct evaluation, realization and attempt IDs. Internal steps are not attempts. Initially each realization has one attempt; recording attempt IDs does not authorize automatic retries.
- Use version-1 JSON metadata, an append-only JSON-lines attempt log and NumPy .npz array artifacts. Reject unsupported schema versions.
- Hash exact artifact file bytes with SHA-256 for integrity; retain existing mesh/target identity conventions separately.
- Write into a temporary location, validate referenced artifacts, and publish the completion manifest by atomic rename on the same filesystem. Reject duplicate evaluation/attempt IDs and never overwrite previous history. Artifacts without a valid completion manifest remain incomplete and ineligible.
- Always retain failure metadata and counters. These include identities, policy/exploration/problem/initialization provenance, outcome/category/reason, available progress and convergence diagnostics, thresholds and budgets, timestamps, validity, attempt/realization counts, solver work counts where exposed, budget counters and separately defined actor/critic update counts. Record unavailable/nonfinite diagnostics as null with an explicit reason, not JSON NaN/infinity.
- Failed transient numerical fields are optional debugging artifacts, explicitly labelled unfinished and invalid for equilibrium learning. Their absence must not prevent recording the failure. Required provenance must not become optional with these arrays.
- Preserve failed/interrupted outcomes and their budget usage, but never give them an accepted equilibrium profile score or replay eligibility. Initial eligibility requires all prescribed realizations to succeed; no successful-subset admission or automatic retries.

Scope: validate, finalize, save and reload supplied records. Do not implement solver orchestration, production policy snapshots, retry/recovery procedures, replay sampling/eviction or full training checkpoint/resume. These belong to subsequent tasks. Reserve realization-linked fields for later flow-dependent records without implementing that extension now.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Version-1 evaluation, realization and cell schemas identify evaluation/realization/attempt IDs, behavior artifact/hash and base/collection/ingestion versions, exploration provenance, case/mesh/target, observation transforms and action mapping, raw/executed/base actions, geometry, terminal returns, convergence budgets and attempt provenance. Actor and critic counters have distinct documented meanings; target diagnostics remain outside inference inputs.
- [x] #2 Finalized records own independent read-only arrays and fixed metadata. Validation rejects inconsistent IDs, shapes, cell coverage and outcomes. Completed-valid, failed and interrupted outcomes are distinct; eligibility requires every prescribed realization to succeed, and invalid/unfinished profiles cannot become accepted equilibrium scores or equilibrium cell records.
- [x] #3 Every attempt is preserved in an append-only JSON-lines log, including failure/interruption metadata and counters, with explicit availability/nonfinite reasons for nullable diagnostics. Failed work counts against its declared budget; duplicate attempt/evaluation IDs cannot overwrite or erase history. No automatic retry behavior is introduced.
- [x] #4 JSON metadata and .npz artifacts round-trip through a version-1 writer/reader. SHA-256 checks of exact referenced file bytes detect missing or altered artifacts, while existing mesh/target identity conventions remain unchanged. Unsupported versions and nonstandard JSON NaN/infinity are rejected.
- [x] #5 Persistence precedes replay admission: required artifacts are written and validated before a completion manifest is atomically published on the same filesystem. A whole validated group is exposed for later in-memory admission only after successful publication; write/validation failures and missing completion manifests cannot expose a replay-eligible group.
- [x] #6 Failed transient arrays are optional and, when saved, explicitly marked as debugging-only and invalid for equilibrium learning. Failure metadata, counters and required provenance remain mandatory whether or not those arrays are saved.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 A version-1 schema/storage document specifies field names, units, shapes, ID uniqueness scope, outcome/eligibility rules, counter definitions, nullable diagnostics, file layout, hashes and publication ordering, with valid and failed examples.
- [x] #2 Focused tests prove independent array ownership and finalized immutability, reject malformed/inconsistent records, and exclude failed/interrupted/partial outcomes from equilibrium learning.
- [x] #3 Persistence tests cover round trips, missing/corrupted files, unsupported versions, duplicate IDs, optional failure arrays, preserved failure counters and interrupted/failed writes before publication.
- [x] #4 Relevant existing Python tests and the new focused tests pass; commands and results are recorded in implementation notes. No physical-model validation is claimed.
- [x] #5 Implementation and documentation stay within the record/storage boundary; the plan matches the delivered work and records the handoff to lifecycle, replay and checkpoint tasks.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Approved by user: implement the previously reviewed six-step plan.
1. Define strict v1 metadata and owned immutable array records, preserving existing mesh/target identities.
2. Test and implement finalization, coverage/outcome validation and full-group eligibility.
3. Test and implement append-only start/outcome attempt events with mandatory provenance and counters; preserve interrupted starts.
4. Test and implement strict JSON/NPZ round trips and exact-byte artifact integrity.
5. Test temporary staging, exclusive ID reservation and atomic completion publication; only expose persisted validated groups.
6. Document schemas/examples and run focused plus existing Python tests; record boundaries for tasks 29/30/32/33/38.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Storage and record decisions agreed with the user. Task remains To Do while the proposed implementation plan is reviewed; no implementation or acceptance verification has started.

Implemented python/channel_rans/records.py, docs/evaluation-evidence-v1.md, runnable python/examples/evaluation_evidence.py, README link, and two focused test modules. Strict v1 evaluation/realization/cell records use fixed JSON metadata and independently owned immutable byte-backed arrays; fresh read-only view headers also prevent dtype/shape changes from altering the group. Coordinate definitions exclude target diagnostics from inference. Supplied TASK-21 local/global reward provenance and returns are retained.
Append-only start/outcome events preserve mandatory provenance, failures, interruptions and invocation/budget work; file locking, permanent evaluation reservations and globally unique attempt IDs prevent overwrites/retries. External interruptions without a solver result preserve explicit unavailable work counts, not invented zeros. Actor versions mean actor optimizer steps; critic updates are separate. Whole-evaluation budget units and invocation budget units are distinct.
Persistence copies and hashes exact artifact bytes, validates strict JSON/NPZ and log agreement, flushes artifacts, and publishes completion by same-directory atomic rename. Only persisted, revalidated full-success groups expose replay_group. Failed/transient arrays are optional and explicitly debugging-only. Torn logs and interrupted publication fail closed; no automatic recovery or retry. This local POSIX filesystem boundary is documented.
Test-first evidence: first focused collection failed on the intentionally missing records module; later storage tests failed on the missing storage API, then passed after implementation. Existing reward/experiment/action baseline passed 122 tests after exposing the existing CPU Torch dependency path; the first attempt without that path failed collection because Torch was unavailable, not a source regression.
Final focused command: PYTHONPATH=python build/task25-venv/bin/python -m pytest tests/python/test_records.py tests/python/test_record_storage_failures.py -q — 69 passed. Covers complete/mixed/partial groups, independent immutable arrays/metadata, malformed records, nullable diagnostics, two-realization grouping, optional debugging arrays, failures/counters, missing/corrupt/unsupported files, duplicates, concurrent writers, unclosed/torn logs, injected I/O/validation/rename faults and KeyboardInterrupt before publication.
Regression command: PYTHONPATH="$PWD/build/task28-check/package:$PWD/build/task-4-dev-venv/lib/python3.11/site-packages" TASK25_RUN_SOLVER="$PWD/build/task25-python-Release/run_solver" build/task25-venv/bin/python -m pytest tests/python tests/test_physical_target.py tests/test_baselines.py tests/test_action_sensitivity.py -q — 295 passed plus 9 subtests. Staged current package sources with the existing TASK-25 Release extension; no C++ changes or fresh rebuild. Existing CUDA-driver warning did not affect CPU tests.
Runnable examples saved/reloaded valid and failed evidence in fresh temporary directories; only valid exposed eligibility. git diff --check passed. This verifies software contracts, not physical-model validity.
Handoff: TASK-29/30 invoke/log actual solves and pause on failure; TASK-32 produces actual frozen behavior/exploration artifacts; TASK-33 admits/samples whole in-memory groups; TASK-38 owns recovery/checkpoint/resume. None of that later work was implemented.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented immutable v1 evaluation/realization/cell evidence and append-only attempt logging with mandatory failure provenance and budget accounting. Added strict JSON/NPZ storage, exact-file SHA-256 integrity and atomic persist-first publication; only whole all-success groups are exposed for later replay. Documented schemas and runnable valid/failed examples. Verified 69 focused tests, 295 regression tests plus 9 subtests, example round trips and git diff --check. No solver orchestration, retry, replay sampling or checkpoint/resume behavior added; no physical-model validation claimed.
<!-- SECTION:FINAL_SUMMARY:END -->
