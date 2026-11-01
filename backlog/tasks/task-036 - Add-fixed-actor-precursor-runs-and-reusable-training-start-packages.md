---
id: TASK-036
title: Add fixed-actor precursor runs and reusable training-start packages
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-01 17:13'
updated_date: '2026-11-01 21:22'
labels: []
dependencies:
  - TASK-027
  - TASK-035
references:
  - docs/restart.md
  - docs/task027-v5-results.md
  - docs/checkpoints.md
  - docs/live-run-validation.md
  - docs/live-qualification.md
documentation:
  - docs/returns.md
  - docs/device-returns.md
  - docs/task036-opening-audit.md
type: feature
ordinal: 39000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to develop a flow around a selected pretrained actor before training, review its baseline profile error over configurable measurement windows, and reuse the resulting solver state as the initial condition for fresh training experiments. This must also support taking an existing training-start package, selecting a different pretrained actor, settling again and producing a new package. The starting numerical case is the original mesh/flow/reference setup used by TASK-023/025; their noisy, updating live-training smoke configurations are not fixed-actor baselines.

Begin implementation with an audit of the completed TASK-027 state capture/restore implementation and its actual qualification evidence. Derive package contents, capture/restore ordering and compatibility checks from that audit rather than inventing another restart format or assuming a plain flow restart is sufficient. Reuse TASK-035 collection/scoring/CSV machinery, extending its supported use to a learner-free precursor; TASK-035 currently specifies live-training-only use. No duplicate scorer, diagnostic implementation or dummy learner. This task owns the precursor-to-fresh-training handoff, not resuming an existing learner.

No source implementation or solver execution is authorized by task creation. Production durations, scientific adequacy and execution resources are selected for individual runs. Preserve existing work and historical evidence; clarify material audit findings with the user before proceeding.

Agreed clarifications: COLLECTION_DIAGNOSTIC is optional for precursors as well as training; disabling it suppresses the cumulative diagnostic CSV, not final measurement-window summaries or the final training-start package. Zero settling steps are permitted without a scientific adequacy claim. The opening audit must propose package compatibility rules and saved-tail/replacement-actor ordering for explicit user review before implementation; neither decision is settled by this clarification.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The opening audit documents TASK-027 capture position, pending-tail/prepared-field handling, required flow/controller/wall/filter histories and companion files, input/build/software compatibility checks and actual verified restrictions. It defines the training-start package and supported restore ordering using existing state-handling machinery; unresolved material decisions are raised before implementation proceeds. After the audit, the proposed package compatibility rules (permitted versus rejected changes) and saved-tail completion/replacement-actor installation ordering must be reviewed and agreed with the user before implementation; these decisions are not assumed in advance.
- [ ] #2 Reusable precursor preparation and execution entrypoints accept one explicit configuration selecting a pretrained actor, starting state, fresh run identity/output, nonnegative settling step count (zero is permitted), a nonempty list of positive measurement-window step counts and execution resources. Preparation starts no solver/GPU work, validates settings and finite step/output/memory reservations, and records resolved settings and input/build identities. Exact command names and file layout are documented; no bespoke per-actor script editing is required.
- [ ] #3 Both starting-state routes are supported: an explicit solver mesh/flow restart, including the original TASK-023/025 starting flow, and a saved training-start package. Raw-restart startup requirements and any intentionally initialized or unavailable histories are explicit; package loading restores the required saved solver histories. Invalid, incomplete or incompatible inputs fail clearly rather than silently dropping history or treating an incomplete file as a package.
- [ ] #4 A selected actor is installed before settling and remains fixed throughout settling and every measurement window, with zero parameter noise, no actor/critic updates and no dummy learner, training replay or optimizer requirement. Package-producing actor identity and newly selected actor identity are recorded separately; choosing a different compatible pretrained actor when starting from a package is supported, not rejected solely because its weights differ.
- [ ] #5 Exactly the configured initial settling steps are excluded from baseline accumulation. Measurement windows execute consecutively with their configured lengths; flow and required solver histories continue without resets or inserted settling gaps. Only measurement counters/accumulators reset between windows, with each window unambiguously identified and no dropped or duplicated accepted collection interval at transitions. With zero settling, measurement starts at the first eligible completed step after the agreed startup/restore sequence; no initial-state sample or implied settling interval is added. Zero settling is not a claim that the flow is settled.
- [ ] #6 The precursor shares TASK-035 accumulation, scoring and diagnostic output implementation rather than reproducing it. The human-managed charles_ig.in COLLECTION_DIAGNOSTIC N directive remains optional and the sole diagnostic-cadence setting; absence disables cumulative diagnostic CSV output without preventing measurement windows, final window summaries or package creation. When enabled, precursor validation explicitly supports its learner-free collection setup, records the resolved cadence/location and does not rewrite the human input or introduce a competing TOML cadence override. Shared extensions preserve existing live-training behaviour and scoring. Shared CSV writing follows the consistent TASK-035/037 column and empty-value conventions without making instantaneous diagnostics a prerequisite. Precursor CSVs belong to the fresh precursor run output directory; fresh training started from a package writes diagnostics to its current training segment.
- [ ] #7 When COLLECTION_DIAGNOSTIC is enabled, for each window, collection-diagnostic.csv uses the shared documented schema and actual actor/window provenance, outputs every N accepted collection steps and the final endpoint exactly once, and resets cumulative averaging only at the next window. Scores use all scored cells and the fixed bin/reference/floor contract with time averaging before spatial averaging/error. Cadence 1, non-dividing cadence and cadence longer than a window are supported; settling is excluded, readouts do not reset accumulation, and final readouts agree with terminal scoring. Each endpoint retains the completed measurement window and actor context even if transition handling has already advanced the next window; training-only episode/segment fields are empty where not applicable.
- [ ] #8 Reviewable output always retains per-window final profile/error summaries with actual step/time/duration and actor identity, whether or not COLLECTION_DIAGNOSTIC is enabled. When enabled, the shared diagnostic CSV additionally retains cumulative profiles/errors within each window; when absent, no collection-diagnostic.csv is created. Positive profile error versus negative return is documented. Window errors are not silently averaged into a purported combined baseline; cumulative smoothing or a configured settling duration is not represented as proof of convergence or physical validity. Plotting and automatic convergence/window-length selection are not required.
- [ ] #9 After the final complete measurement window, the workflow saves one complete, integrity-checked training-start package at the audited solver boundary. It includes the required solver state/history and enough actor, case, scoring, input/build and capture-step/time provenance for validated reuse. Publication is safe against partial writes and does not overwrite existing packages; saved state is not confused with a complete training-resume checkpoint.
- [ ] #10 A fresh training run can select the saved package directly without manual extraction/copying of restart and companion files. Required solver state is restored through audited shared machinery while replay, actor/critic optimizer state, learner counters and exploration state are newly initialized for the new experiment. The producing actor is the default training actor; any explicitly selected replacement is validated and recorded. Compatibility rules distinguish permitted changes from rejected ones, preserve source-package provenance and leave source files unchanged.
- [ ] #11 A saved package is also directly selectable by a later precursor run, including one with different compatible pretrained weights, enabling package -> selected actor -> settling -> measurements -> new package. Fresh output identities are required. Interruptions/failures leave clearly marked incomplete output and retained flushed diagnostics when enabled, not a successful final package; write/capture/restore failures stop clearly. Automatic precursor recovery/resume is outside this task.
- [ ] #12 Automated CPU/native tests cover both input routes, fixed weights/no learner, exact settling/window boundaries and resets including zero settling, diagnostic-enabled and diagnostic-disabled operation with unconditional final window summaries and package creation, shared cumulative/final scores and cadence edge cases, package integrity/compatibility/failure paths and fresh training-state initialization. Separately approved bounded actual single-rank solver integration verifies raw-start precursor capture, package-start precursor with a different compatible actor, and direct fresh-training startup from the produced package, checking state continuity/restore ordering against the audited contract. Existing live-training diagnostic and restart regressions remain passing; mocks alone do not establish solver handoff correctness.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Retain the opening TASK-027 audit, resolved package/compatibility contract, changed-path list, exact reproducible test commands/results and implementation-versus-actual-solver verification distinctions. No acceptance item is checked merely because TASK-027 or TASK-035 passed independently.
- [ ] #2 Provide documented precursor prepare/run examples for original restart and saved-package inputs, different-actor reuse, diagnostic/window interpretation, expected artifacts and failure checks, plus a direct fresh-training package-selection example. Clearly distinguish fresh training initialization from training resume and state unsupported recovery/extension cases.
- [ ] #3 Before expensive builds or any GPU/CFD execution, declare exact fresh scenarios, input/build identities, allocation and CPU/build/GPU/CFD wall-time, step, host/device-memory and output budgets and obtain explicit approval. Historical task permissions are consumed, not inherited; retain fail-closed resource checks, finite supervision and no unapproved retries or production runs.
- [ ] #4 Retain independent scoring/state-handoff evidence and finite output/memory accounting for the short integration runs. Separate CPU/native/device checks from actual solver verification; do not close with required handoff scenarios unverified or claim long-run reliability, physical validity, useful learning or scientifically sufficient settling/averaging.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Audit-only phase authorized by user.
1. Inspect TASK-027 capture/restore code, companion histories, compatibility guards and retained actual solver evidence.
2. Inspect TASK-035 reusable collection/CSV code and current learner coupling; map raw restart and fresh-training integration gaps.
3. Write docs/task036-opening-audit.md with source/evidence references, proposed package and restore contract, compatibility table, verification options and unresolved decisions.
4. Return findings for user review; stop before runtime implementation, builds, tests requiring execution approval, or any GPU/CFD work.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Opening audit documented in docs/task036-opening-audit.md. Inspected current TASK027 solver/payload/restore code, raw-start log, retained v5 exact comparison reports, and TASK035 collector/CSV code. Main decisions pending user review: A producing-actor prepared first RHS versus different actor/zero settling; B retained pre-existing pressure-history initialization/coverage limitation; C proposed package compatibility table; D three handoffs with exact state/tail checks versus stronger same-actor/uninterrupted controls (potential additional runs/steps). Proposes distinct package owner/manifest reusing prepared schema2 and shared state machinery, not fake learner/checkpoint state. Runtime gaps include learner-free capture/windows/CSV and direct fresh-training package startup. Audit only: no runtime implementation, tests/build/preparation/GPU/CFD execution or historical rewrites. No AC/DoD checked. Paused for user clarification before implementation; all execution budgets remain unapproved.
<!-- SECTION:NOTES:END -->
