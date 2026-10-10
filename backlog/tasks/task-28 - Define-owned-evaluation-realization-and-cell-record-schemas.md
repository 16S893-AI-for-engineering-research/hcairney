---
id: TASK-28
title: 'Define owned evaluation, realization and cell record schemas'
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 22:54'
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
- [ ] #1 Version-1 evaluation, realization and cell schemas identify evaluation/realization/attempt IDs, behavior artifact/hash and base/collection/ingestion versions, exploration provenance, case/mesh/target, observation transforms and action mapping, raw/executed/base actions, geometry, terminal returns, convergence budgets and attempt provenance. Actor and critic counters have distinct documented meanings; target diagnostics remain outside inference inputs.
- [ ] #2 Finalized records own independent read-only arrays and fixed metadata. Validation rejects inconsistent IDs, shapes, cell coverage and outcomes. Completed-valid, failed and interrupted outcomes are distinct; eligibility requires every prescribed realization to succeed, and invalid/unfinished profiles cannot become accepted equilibrium scores or equilibrium cell records.
- [ ] #3 Every attempt is preserved in an append-only JSON-lines log, including failure/interruption metadata and counters, with explicit availability/nonfinite reasons for nullable diagnostics. Failed work counts against its declared budget; duplicate attempt/evaluation IDs cannot overwrite or erase history. No automatic retry behavior is introduced.
- [ ] #4 JSON metadata and .npz artifacts round-trip through a version-1 writer/reader. SHA-256 checks of exact referenced file bytes detect missing or altered artifacts, while existing mesh/target identity conventions remain unchanged. Unsupported versions and nonstandard JSON NaN/infinity are rejected.
- [ ] #5 Persistence precedes replay admission: required artifacts are written and validated before a completion manifest is atomically published on the same filesystem. A whole validated group is exposed for later in-memory admission only after successful publication; write/validation failures and missing completion manifests cannot expose a replay-eligible group.
- [ ] #6 Failed transient arrays are optional and, when saved, explicitly marked as debugging-only and invalid for equilibrium learning. Failure metadata, counters and required provenance remain mandatory whether or not those arrays are saved.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 A version-1 schema/storage document specifies field names, units, shapes, ID uniqueness scope, outcome/eligibility rules, counter definitions, nullable diagnostics, file layout, hashes and publication ordering, with valid and failed examples.
- [ ] #2 Focused tests prove independent array ownership and finalized immutability, reject malformed/inconsistent records, and exclude failed/interrupted/partial outcomes from equilibrium learning.
- [ ] #3 Persistence tests cover round trips, missing/corrupted files, unsupported versions, duplicate IDs, optional failure arrays, preserved failure counters and interrupted/failed writes before publication.
- [ ] #4 Relevant existing Python tests and the new focused tests pass; commands and results are recorded in implementation notes. No physical-model validation is claimed.
- [ ] #5 Implementation and documentation stay within the record/storage boundary; the plan matches the delivered work and records the handoff to lifecycle, replay and checkpoint tasks.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Proposed implementation plan — awaiting user review; no implementation started.

1. Review TASK-25/TASK-26 interfaces, existing target identities and reward results. Map their fields into a version-1 record/storage document and define array shapes, units, ID uniqueness scope, counter meanings and outcome validation rules. Include a valid single-unforced evaluation and a failed-attempt example.
2. Add focused tests first for record construction, identity/shape/cell-coverage checks, independent ownership, immutable finalization and all-realizations-success eligibility. Implement the record layer, likely in python/channel_rans/records.py, without solver or learner dependencies.
3. Define the append-only attempt-log events so an invocation is recorded before work and its outcome is appended without rewriting history. Test mandatory failure metadata/counters, interruption with no outcome event, nullable diagnostics and duplicate-ID rejection. Implement this persistence interface; actual orchestration remains TASK-29/TASK-30.
4. Add writer/reader tests and implement JSON metadata plus .npz artifacts, strict schema checks, exact-file SHA-256 verification and optional debugging-only failed arrays. Preserve existing mesh/target content identities.
5. Test interrupted writes and injected write/validation failures. Implement temporary artifact staging and same-filesystem atomic completion-manifest publication. Expose a validated persisted group for subsequent whole-group admission, without implementing replay itself.
6. Run focused and relevant existing Python tests; document results and usage. Review every acceptance criterion against evidence and confirm handoff boundaries for TASK-29/TASK-30, TASK-32, TASK-33 and TASK-38 before completion.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Storage and record decisions agreed with the user. Task remains To Do while the proposed implementation plan is reviewed; no implementation or acceptance verification has started.
<!-- SECTION:NOTES:END -->
