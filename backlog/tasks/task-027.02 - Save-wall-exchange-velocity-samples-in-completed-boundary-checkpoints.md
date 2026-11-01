---
id: TASK-027.02
title: Save wall-exchange velocity samples in completed-boundary checkpoints
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-01 01:44'
updated_date: '2026-11-01 02:08'
labels:
  - stage-6
milestone: m-5
dependencies:
  - TASK-027.01
references:
  - docs/task027-wall-exchange-gap.md
  - docs/task027-progress.md
  - docs/checkpoints.md
  - docs/checkpoint-solver-audit.md
parent_task_id: TASK-027
type: bug
ordinal: 38000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-027 source review found required cross-stage wall state absent from completed-boundary checkpoints. WM_BFM_EXCHANGE prepares exchanged velocity samples in each wall zone GPU u_recv_d buffer during stage-one RHS preparation, then reuses them in subsequent RHS stages. The first-stage RHS IS already saved; these separate velocity samples are not. The next advance consumes the saved first RHS then assembles stage two before another stage-one exchange. The existing syncFromHostAfterRestartRead hook restores wall histories but clears u_recv_d. Neither zeroing this cache nor repeating the full first-stage calculation is valid continuation: the latter also changes wall histories.

User decision: save the actual samples rather than reconstructing them. Keep existing checkpoint version numbers (prepared schema 2 and existing outer schemas); this is a correction to an as-yet solver-unqualified format, not a backwards-compatible extension. Do not add a new format version, guessed defaults, migration or an alternate reconstruction path. Existing synthetic fixtures must be updated as needed. Missing required sample data must fail clearly; historical artifacts must not be rewritten. No actual solver checkpoints/qualification runs are recorded for TASK-027; recorded aggregate CFD usage remains 0 started steps/0 seconds.

Scope is capture, validation, exact load support and its boundary integration contract, bounded CPU/native tests, resource accounting and handoff. Full solver startup/pending-tail re-entry, process launcher, uninterrupted-versus-resumed CFD comparison and production restart qualification remain parent TASK-027 work. No new CFD run, scenario or resource allowance is authorized by this subtask. Parent limits apply: CPU one numerical thread/CUDA hidden, at most 300 seconds per command and 2 GiB target RSS; builds at most 2 jobs/1800 seconds each/5 GiB new files. Any numerical acceptance failure requires user review as specified by the parent.

Original-source requirement: capture and wall-cache load hooks must be supplied for the designated original training solver, not only a temporary mirror. Parent authorization covers narrowly required changes under /mnt/cissnei_data1/hcairney/PyCharLES_SGS_HC_MOD/charles_sources/CharLES_Save_newNudging_BL_TensorSGS/src/BFM_RL_HC_TEST/. Reverify current revision/edits before changing files, preserve unrelated changes and retain reproducible patches/source identities. Other reference projects and legacy smarties remain unchanged. Matching bounded adapter/solver compilation is in scope; final combined build pinning and actual qualification remain the parent responsibility. Review the completed TASK-027.01 timing change and coordinate its original-source integration without silently resetting it.

Read docs/task027-wall-exchange-gap.md for source locations and identities, then inspect current code before planning. This subtask is for a fresh session: creation does not start implementation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Completed-boundary capture saves exact raw wall-exchange receive velocity samples for every supported wall zone, without updating wall histories, controller state, RHS or flow; existing first-stage RHS and timing capture remain unchanged.
- [ ] #2 Sample data and bounded metadata are bound to the same checkpoint endpoint and integrity manifest, with unambiguous wall-zone, sample extent, dtype and exchange-order association. Missing, truncated, corrupt or mismatched data is rejected clearly; zero-sample zones are handled explicitly.
- [ ] #3 Existing checkpoint version numbers are retained. All relevant writers, integrity validators and continuation readers consistently require the corrected wall-sample content for new supported checkpoints, without inferred values, silent omission or rewriting historical artifacts.
- [ ] #4 An exact sample-loading interface restores captured bytes into matching allocated wall buffers after any restart-history hook that clears them, without numerical conversion or repeating exchange, wall-model, controller or RHS calculations. Full solver re-entry remains parent work.
- [ ] #5 Checkpoint storage, metadata, scratch and restore memory accounting include the added samples with finite enforced limits; previous total limits are not silently raised.
- [ ] #6 Bounded CPU/native tests verify exact sample bytes, per-zone and ordering associations, correct restore ordering, zero-sample handling, malformed/missing data rejection and capture without field/history updates. Tests exercise real serialization/loading; CPU substitutes are not reported as CFD equivalence.
- [ ] #7 Required solver capture/load hooks are integrated into the designated original training source with preserved unrelated edits, reproducible patches and before/after source identities. Matching adapter and solver compile under parent build limits; no solver execution is required by this subtask.
- [ ] #8 Checkpoint/audit/parent handoff documentation records the same-version correction, sample layout and restore contract, source/build identities, changed paths, exact bounded commands/results and outstanding full-restart qualification. No additional CFD budget or passed parent acceptance criterion is claimed.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reverify original source identities and preserve the completed timing change; inspect capture, wall order and resource contracts.
2. Test-first append exact per-zone float32 receive samples and int32 sample-to-face order to prepared.bin, with bounded wall metadata in schema 2 and unchanged outer versions/total limits.
3. Require corrected content in writers/validators/readers; add streaming exact load with zone/extent/order validation and history-reload-before-sample-copy contract.
4. Integrate narrow timing/capture/load hooks into the original designated training source, preserving unrelated edits and retaining reproducible patches/identities.
5. Run bounded CPU/native regression checks and matching adapter/original solver compile-only builds under existing limits; document resource accounting, commands, identities and parent handoff. No GPU/solver execution.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented corrected schema-2 per-zone sample/order serialization, Python integrity/layout checks, streaming exact native loading with prevalidated allocation/order and history callback before sample copies, finite restore deadline and resource reservations. Original target reverified clean at revision 9fe3c97936b95f92890447e5db9c844c396a09c6; integrated timing forward plus wall descriptor hook and transitive header build dependencies, preserving prior source snapshots. Baseline59 tests passed35.19s; focused62 passed53.97s; expanded wall/bridge25 passed18.20s. Adapter compile11.18s and original solver compile/link27.33s plus dependency-complete rebuild30.84s succeeded under -j2/1800s. No executable invocation/GPU/CFD; aggregate0 steps/0s. Full regression and final handoff/identities pending.
<!-- SECTION:NOTES:END -->
