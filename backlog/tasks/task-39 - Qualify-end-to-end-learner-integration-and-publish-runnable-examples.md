---
id: TASK-39
title: Qualify end-to-end learner integration and publish runnable examples
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-13 06:13'
labels:
  - implementation
milestone: m-5
dependencies:
  - TASK-38
references:
  - implementation_guide.md
ordinal: 39000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 7 Phase 8; 8.

Component tests must be joined before spending physical-study budgets.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A fixture-based one-process happy-path smoke run uses a purpose-built tiny configuration, validates dry-run/setup, scripted evaluation, training from boundary 0 to 2, checkpoint publication at interval 1, same-run resume to total training cap 3, final unperturbed evaluation, expected audit/evidence files, complete replay groups, terminal learner update records, snapshot isolation, and identical-field scripted/learned parity.
- [ ] #2 A separate focused failure smoke test forces a solver/evaluation failure and verifies training pauses, no automatic recovery or noise redraw occurs, and failed or incomplete evaluation groups are not admitted to replay or presented as equilibrium records.
- [ ] #3 Checkpoint/resume checks in this task are structural integration checks only: checkpoint generations, segment/provenance records, budget continuation and expected files are verified, while exact uninterrupted-versus-resumed equality remains the responsibility and prerequisite of completed TASK-38.
- [ ] #4 Timing output is written by the runnable smoke path with schema 'channel-rans-task39-timings-v1', inclusive wall-clock semantics, required buckets for setup, scripted_evaluation, learned_evaluation, solver, inference_callback, data_transfer, replay, learner_update, checkpoint_io and total, plus basic counts for evaluations, solver calls, learner updates and checkpoints.
- [ ] #5 Clean standalone Debug and Release builds pass through scripts/check_clean_builds.sh, Python Debug/Release package or binding checks pass through the documented Python workflow, and Release binding-level invalid-data tests are included in the recorded evidence.
- [ ] #6 docs/task-39-learner-integration.md publishes tested setup, scripted, train, resume and unperturbed-evaluation commands, explains purpose and non-goals, documents expected outputs and timing semantics, and uses real existing fixtures; examples that require physical data fail loudly if those files are absent and never silently substitute synthetic data.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 TASK-38 is Done before any TASK-39 source or test implementation begins; this planning update alone does not start implementation.
- [ ] #2 Automated TASK-39 tests use temporary output directories or fresh documented output paths, are deterministic, and do not spend physical-study budgets beyond the tiny smoke run.
- [ ] #3 Dedicated smoke configs are added only if existing configs do not exactly fit; any added configs are named for TASK-39 and do not become hidden defaults.
- [ ] #4 docs/task-39-learner-integration.md records the exact commands run, expected artifacts, timing file path, no-synthetic-fallback rule, and a clear statement that this is software qualification, not physical-model validation.
- [ ] #5 Verification evidence covers the focused TASK-39 tests, clean standalone Debug/Release builds, Python/binding checks including Release invalid-data rejection, and documented runnable examples.
- [ ] #6 No learner design changes, physical-fit budget choices, policy ranking conclusions, transfer, concurrency, or TASK-40 study decisions are bundled into this gate.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Wait until TASK-38 is terminal Done, then re-read TASK-39, TASK-38 final notes, implementation_guide.md Phase 8/Section 8, and the current training/checkpoint/scripted documentation before changing source.
2. Inspect current configs, training CLI, checkpoint/resume outputs, scripted evaluation, unperturbed evaluation, failure handling and timing hooks. Choose the smallest purpose-built smoke config needed to exercise the full machinery; target 3 completed training evaluations, checkpoint interval 1, run 0→2 then same-run resume to total cap 3, and keep failure handling in a separate forced-failure fixture.
3. Add failing fixture-based tests first for the happy-path structural smoke, timing schema, no-synthetic-fallback behavior, and the separate failure-pause/incomplete-replay-exclusion path. Use temporary output directories and structural checks rather than duplicating TASK-38 exact-resume equality tests.
4. Add or adapt TASK-39 smoke configs only as needed. Preserve frozen TASK-35 learner/settings contracts and TASK-38 resume contract; do not add hidden defaults or physical-study budgets.
5. Implement any missing inclusive wall-clock timing reporting with stable required buckets and counts, written to the documented run output. Document that buckets may be nested and are operational diagnostics, not additive performance accounting.
6. Wire the smoke paths so scripted/setup/train/resume/unperturbed examples use real existing fixtures. Add explicit missing-file tests for physical data so physical examples fail loudly instead of silently falling back to synthetic/reference targets.
7. Create docs/task-39-learner-integration.md with purpose, non-goals, exact commands, expected artifacts, timing schema, resume example, failure-pause example, build/Python verification commands, no-synthetic-fallback rule, and a clear no-physical-validation claim.
8. Run focused TASK-39 tests, relevant existing Python tests, scripts/check_clean_builds.sh, the documented Python Debug/Release binding workflow, and the documented example commands. Record objective evidence in the task implementation notes and docs.
9. Finalize only after all acceptance criteria and Definition of Done items have evidence; do not move on to TASK-40 decisions or physical fitting inside TASK-39.

Implementation refinement: add opt-in context-local timing instrumentation to existing real operations, plus a TASK-39 smoke CLI that writes explicit temporary/fresh configs, keeps frozen learning settings except tiny replay warmup/budget/cadence, runs scripted parity, 0-to-2 and resume-to-3, and records timing/evidence. No general training defaults change.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning clarification from user discussion: TASK-39 remains To Do and blocked on TASK-38 completion. Runnable examples will live in docs/task-39-learner-integration.md. The smoke budget should be tiny, approximately 3 completed training evaluations with checkpoint interval 1 and a 0→2 then resume-to-3 flow. Resume checks here are structural because TASK-38 owns exact equality. Timing uses inclusive wall-clock buckets. Failure-pause testing is separate from the happy path. No source edits or implementation were performed in this update.
<!-- SECTION:NOTES:END -->
