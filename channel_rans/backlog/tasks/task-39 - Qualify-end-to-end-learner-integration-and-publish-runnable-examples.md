---
id: TASK-39
title: Qualify end-to-end learner integration and publish runnable examples
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-13 06:52'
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
- [x] #1 A fixture-based one-process happy-path smoke run uses a purpose-built tiny configuration, validates dry-run/setup, scripted evaluation, training from boundary 0 to 2, checkpoint publication at interval 1, same-run resume to total training cap 3, final unperturbed evaluation, expected audit/evidence files, complete replay groups, terminal learner update records, snapshot isolation, and identical-field scripted/learned parity.
- [x] #2 A separate focused failure smoke test forces a solver/evaluation failure and verifies training pauses, no automatic recovery or noise redraw occurs, and failed or incomplete evaluation groups are not admitted to replay or presented as equilibrium records.
- [x] #3 Checkpoint/resume checks in this task are structural integration checks only: checkpoint generations, segment/provenance records, budget continuation and expected files are verified, while exact uninterrupted-versus-resumed equality remains the responsibility and prerequisite of completed TASK-38.
- [x] #4 Timing output is written by the runnable smoke path with schema 'channel-rans-task39-timings-v1', inclusive wall-clock semantics, required buckets for setup, scripted_evaluation, learned_evaluation, solver, inference_callback, data_transfer, replay, learner_update, checkpoint_io and total, plus basic counts for evaluations, solver calls, learner updates and checkpoints.
- [x] #5 Clean standalone Debug and Release builds pass through scripts/check_clean_builds.sh, Python Debug/Release package or binding checks pass through the documented Python workflow, and Release binding-level invalid-data tests are included in the recorded evidence.
- [x] #6 docs/task-39-learner-integration.md publishes tested setup, scripted, train, resume and unperturbed-evaluation commands, explains purpose and non-goals, documents expected outputs and timing semantics, and uses real existing fixtures; examples that require physical data fail loudly if those files are absent and never silently substitute synthetic data.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 TASK-38 is Done before any TASK-39 source or test implementation begins; this planning update alone does not start implementation.
- [x] #2 Automated TASK-39 tests use temporary output directories or fresh documented output paths, are deterministic, and do not spend physical-study budgets beyond the tiny smoke run.
- [x] #3 Dedicated smoke configs are added only if existing configs do not exactly fit; any added configs are named for TASK-39 and do not become hidden defaults.
- [x] #4 docs/task-39-learner-integration.md records the exact commands run, expected artifacts, timing file path, no-synthetic-fallback rule, and a clear statement that this is software qualification, not physical-model validation.
- [x] #5 Verification evidence covers the focused TASK-39 tests, clean standalone Debug/Release builds, Python/binding checks including Release invalid-data rejection, and documented runnable examples.
- [x] #6 No learner design changes, physical-fit budget choices, policy ranking conclusions, transfer, concurrency, or TASK-40 study decisions are bundled into this gate.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Confirm TASK-38 Done and review delivered training/checkpoint/scripted contracts.
2. Add failing fixture-based happy-path, missing-target and real failure-pause tests using temporary outputs.
3. Add opt-in context-local inclusive timing around real evaluation, solver, inference, transfer, replay, updates and checkpoint operations.
4. Publish a TASK-39 smoke CLI that generates explicitly named fresh configs from existing physical fixtures and delivered learner settings, with warmup2, cap2 then resume-to3, checkpoint interval1 and selection interval2; verify identical-field parity and snapshot isolation.
5. Run clean standalone Debug/Release builds and the documented persistent-environment Debug/Release editable package rebuild/full test workflow, including Release invalid-data rejection and TASK-38 exact-resume regressions.
6. Execute and document timed smoke, setup-only, scripted, dry-run, train/resume and additional unperturbed-evaluation examples; record structural artifacts/timing/count evidence and finalize TASK-39 only.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning clarification from user discussion: TASK-39 remains To Do and blocked on TASK-38 completion. Runnable examples will live in docs/task-39-learner-integration.md. The smoke budget should be tiny, approximately 3 completed training evaluations with checkpoint interval 1 and a 0→2 then resume-to-3 flow. Resume checks here are structural because TASK-38 owns exact equality. Timing uses inclusive wall-clock buckets. Failure-pause testing is separate from the happy path. No source edits or implementation were performed in this update.

Completed TASK-39 after confirming TASK-38 terminal Done. Test-first focused run failed for missing channel_rans.smoke, then all three dedicated tests passed. Added context-local opt-in timing and a one-process real-fixture smoke path with explicit generated task39 configs (no hidden defaults): unchanged delivered model/rates/exploration/eight-critic-one-actor schedule, only software identity, replay warmup2 and checkpoint interval1 changed. Training0→2 then original-folder resume-to3 produces four generations at boundaries0/1/2/3, continued segment/provenance, complete64-cell replay groups,16 critic and2 actor steps, final noise-free selection at3, exact identical-field scripted/initial-learned parity and snapshot isolation. Separate real max-step failure pauses after one snapshot/solve with no redraw/retry/admission/update or terminal-return equilibrium record; missing projection fails loudly.
Verification: ./scripts/check_clean_builds.sh build/task39-standalone passed clean Debug and Release,29/29 CTest each. Documented persistent-environment package workflow removed build/python then rebuilt editable Debug and Release with pip --no-deps --no-build-isolation; imported identities confirmed correct modes. Full tests/python passed793 each: Debug752.38s, Release590.74s; includes Release test_solver strict invalid/nonfinite arrays and TASK-38 exact fresh-process continuation. Existing CUDA-driver warning only, CPU float64 execution. After setup-only CLI addition, focused TASK39/checkpoint/solver suite passed112 in108.28s. git diff --check passed.
Executed real documented commands: timed smoke at runs/task-39/smoke; setup-only/dry/scripted/new0→2/resume-total3 at runs/task-39/manual; additional checkpoint-loaded unperturbed evaluation in fresh manual/unperturbed folder without training, replay or checkpoint publication. Timing schema channel-rans-task39-timings-v1 has all10 positive inclusive/non-additive wall-clock buckets and counts evaluations7,solver_calls7,learner_updates18,checkpoints4. Generated ignored evidence and stdout/log paths, precise commands and timing limits are recorded in docs/task-39-learner-integration.md; README links it. Existing physical inputs reused, no synthetic fallback or physical-study fitting. Resume evidence here is structural; TASK-38 remains exact-equality owner. No learner design, transfer, concurrency, ranking conclusion or TASK-40 decisions included.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented tiny real-fixture learner qualification and opt-in inclusive timings, with explicit setup/scripted/train0-to2/resume-total3/unperturbed examples and separate failure/no-fallback tests. Verified complete replay, terminal updates, isolation/parity, checkpoint generations/provenance/budget and seven-solve timing counts. Clean standalone Debug/Release29/29 each, Python Debug/Release793 each and final focused112 passed. Documentation records exact commands/artifacts/limits; no physical-validation or TASK-40 study claim.
<!-- SECTION:FINAL_SUMMARY:END -->
