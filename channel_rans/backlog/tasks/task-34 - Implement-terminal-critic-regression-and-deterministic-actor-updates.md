---
id: TASK-34
title: Implement terminal critic regression and deterministic actor updates
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-11 18:55'
labels: []
milestone: m-5
dependencies:
  - TASK-31
  - TASK-33
  - TASK-32
references:
  - implementation_guide.md
ordinal: 34000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Section 6.3; DECISIONS.md, D15.

Implement a reusable terminal learner using the existing actor, local critic, physical action map and complete-evaluation replay batches. This task implements configurable mechanics with explicit toy/test settings; TASK-35 selects and freezes production learning rates, update ratios, batch size and replay budgets. Calibration is not a prerequisite for implementing TASK-34.

User-approved starting decisions:
- Two independent Adam optimizers with separately specified actor and critic learning rates. Require explicit optimizer configuration rather than hidden defaults. Shared adam_betas=[0.9, 0.999] and adam_epsilon=1e-8 are approved provisional starting settings, not calibrated scientific constants.
- weight_decay=0.0, gradient_clipping="none", identity reward scaling, and critic_only_warmup_updates=0 initially. Changes to these choices or additional delayed updates/update gating require an explicit decision and tests.
- Expose separate critic and actor step methods. Sampling and per-evaluation scheduling belong to TASK-36; no collection loop or hidden schedule in the learner. For a critic–actor pair, reuse one batch, step the critic first, then step the actor using the updated critic. Unequal update counts must use an explicitly declared caller schedule.
- Stop on update failure without automatic retry or rollback of already completed steps. If a critic step succeeds and the actor step fails, preserve and report that successful critic step.
- Maintain separate successful critic-step and actor-step counters. Increment actor version after every successful actor optimizer step, including a finite zero-gradient step, but never for critic-only updates or snapshot creation.
- Replay sampling already expresses the declared cell/volume objective: use unweighted batch means and do not apply volume weights again.

Scope guard: no bootstrap, next-state transitions, target networks, discount recursion, solver differentiation, hidden regularization, or optimization of behavior snapshots. TASK-36 owns collection/audit-log integration; TASK-38 owns atomic resume checkpoints. Focused tests verify software behavior, not physical-model validity.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Critic loss is the unweighted batch mean squared error against detached finalized terminal returns, using stored critic observations and executed behavior C; stored inputs are fixed and replay volume weights are not applied a second time.
- [x] #2 Actor loss is the negative unweighted batch mean critic prediction on fixed stored actor/critic observations and current mapped physical C. Critic parameter gradients are frozen while action-to-actor gradients remain connected; original critic gradient flags are restored on success and failure.
- [x] #3 The learner exposes separate critic and actor steps without owning collection or a hidden update schedule. A paired update uses one shared batch, critic first, then actor through the updated critic; unequal update counts require an explicit caller schedule.
- [x] #4 Two independent Adam optimizers update only their respective live models on CPU float64. Configuration requires separate explicit learning rates and shared betas/epsilon; approved starting settings are betas [0.9, 0.999], epsilon 1e-8, zero weight decay, no gradient clipping, identity reward scaling and zero critic-only warmup. No production learning-rate ratio is silently selected.
- [x] #5 Finite losses and gradients are checked before each optimizer step. Failures stop processing without automatic retry or rollback of completed steps; a successful critic step remains committed when a following actor step fails, with critic gradient flags restored and partial progress reported accurately.
- [x] #6 Successful critic-step and actor-step counters are distinct. Actor version advances exactly once per successful actor step, including finite zero-gradient steps, and never on critic-only steps, failed steps or snapshot creation. Frozen base/behavior snapshots and replay data remain unchanged.
- [x] #7 Update results expose actor/critic losses, gradient norms, critic action sensitivity, sampled record ages and action saturation for later audit logging, without introducing update gating.
- [x] #8 Tests exercise the production learner on an analytic toy optimum, exact detached terminal targets, action and actor-parameter finite differences through the approved physical action map, optimizer isolation, snapshot preservation, zero-gradient counters and failure paths. No bootstrap, target networks, discount recursion, extra weighting or hidden regularization is present.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused learner tests and relevant existing model, action, snapshot and replay tests pass; commands and results are recorded in implementation notes.
- [x] #2 Each acceptance criterion has objective test evidence, including failed actor updates after successful critic updates and restoration of critic gradient flags.
- [x] #3 Learner documentation explains its interface, approved provisional Adam settings, batch ordering, failure behavior, counter meanings and diagnostics; D15 records the approved choices during implementation.
- [x] #4 Explicit toy/test settings are clearly separated from TASK-35 production calibration; no test learning rates or budgets become silent production defaults.
- [x] #5 The implementation plan matches the delivered code, task notes identify any remaining limitations, and acceptance/Definition of Done checks are completed only after verification. Collection integration and atomic resume remain out of scope.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Re-read Section 6.3, D15 and the current model, action-map, replay and experiment contracts. Confirm detached batch fields, shape conversions from replay (batch,) to model (batch,1), schema compatibility and CPU float64 ownership. Keep TASK-35 calibration and TASK-36 scheduling outside this task.
2. Add test-first coverage for exact critic/actor losses, stored versus current actions, absence of double weighting and graph detachment boundaries. Use explicit fixture settings, shared betas [0.9, 0.999], epsilon 1e-8, zero weight decay, no clipping and zero critic-only warmup.
3. Implement a small reusable learner module (expected python/channel_rans/learner.py) with validated explicit configuration, two independent Adam instances and separate critic_step/actor_step methods. Establish the shared-batch critic-first paired-use contract without embedding collection or a per-evaluation scheduler.
4. Add finite loss/gradient checks, exception-safe critic parameter freezing, successful-step counters and actor version tracking. Test failures before optimizer steps, preservation/reporting of an already completed critic step when actor processing fails, zero-gradient steps, and unchanged snapshots/replay data.
5. Expose structured per-step diagnostics: losses, gradient norms, action sensitivity, sampled ages and saturation. Define and document their measurement conventions; diagnostics must not silently clip, scale or gate updates.
6. Adapt the TASK-6 analytic toy evidence to exercise the actual learner and approved physical action map rather than only spike helpers. Verify known-optimum learning, action and actor-parameter finite differences away from mapping kinks, and existing boundary-gradient behavior. Add production-model smoke/isolation tests.
7. Run focused and relevant regression tests. Document the interface and evidence (expected docs/task-34-learner.md), update D15 with the approved provisional settings and behavior rules, and record results/limitations in the task. Verify all criteria before completion; leave final rates, budgets and any future warmup change to TASK-35.

Implementation interface: explicit immutable LearnerConfig, TerminalLearner with separate steps and optional one-batch step_pair, structured StepResult and UpdateFailure carrying completed results/counters. Accept schema-bearing CPU float64 nn.Module models so analytic toy critics exercise the same production learner. No caller schedule or collection loop is added.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning-only update following user approval: recorded provisional Adam configuration, shared-batch critic-first ordering, separate step methods, stop-on-failure with preserved completed steps, successful-step/version counters and zero initial critic-only warmup. No source or decision-document edits made; status remains To Do and all checks remain unchecked.

Baseline: channel-rans-dev Python passes 182 existing model/action/snapshot/replay tests. System Python has no pytest; use /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python. First learner test fails as expected because channel_rans.learner does not exist.

Implemented python/channel_rans/learner.py: explicit LearnerConfig (with Experiment adapter), independent Adam optimizers, separate critic_step/actor_step and shared-batch critic-first step_pair. StepResult exposes losses, Euclidean parameter-gradient norm, RMS local dQ/dC, copied admission ages, saturation and successful counters. UpdateFailure preserves completed critic results and owned counters; mixed critic gradient flags are restored in finally. No scheduler, collection, bootstrap, target networks, solver graph, double weighting, hidden regularization or resume implementation. Added docs/task-34-learner.md, README interface link and approved D15 mechanics; preserved concurrently edited implementation/calibration-order text in DECISIONS.md and implementation_guide.md.

Objective evidence (tests/python/test_learner.py, 35 cases): AC1 exact stored-action MSE and analytic coefficient gradients, graph-bearing replay rejection, real volume replay mean; AC2 exact actor loss, production action/actor-parameter centered finite differences, preserved critic gradients/flags on success and failure; AC3 shared-batch updated-critic pair and Experiment adapter leaving unequal scheduling to caller; AC4 explicit settings/optimizer ownership, CPU dtype/frozen-model rejection and shared-storage isolation; AC5 finite critic/actor loss and gradient failures, failed actor after committed critic with accurate partial progress; AC6 zero-gradient versions, critic-only versions, unchanged replay/base/behavior snapshots; AC7 exact diagnostic values including dQ/dC, gradient norms, copied ages and saturation; AC8 representable terminal quadratic fits known coefficients within 1e-5 and bounded actor optimum .65 within 2e-5 with explicit toy-only rates/budgets, plus production models and existing endpoint-gradient tests.

Verification: /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_learner.py tests/python/test_models.py tests/python/test_actions.py tests/python/test_snapshots.py tests/python/test_replay.py tests/python/test_terminal_learner_spike.py tests/python/test_experiment.py -q: 300 passed. Initial broader run: 464 passed / 33 environment failures (stale installed extension lacks Solver.geometry; TASK25_RUN_SOLVER unset). Fresh Release build in build/task34-check, tests ON: ctest --test-dir build/task34-check --output-on-failure: 29/29 passed. Rebuilt with BUILD_TESTING=OFF to match packaging tests, copied current Python package and installed fresh extension locally. Build-local sitecustomize disables stale editable redirect for tests/subprocesses; no environment installation or project source fix was needed. Final command: PYTHONPATH="$PWD/build/task34-check/package" TASK25_RUN_SOLVER="$PWD/build/task34-check/run_solver" /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python -q: 497 passed. One existing CUDA-driver warning; all learner computations CPU. git diff --check clean.

Limitations: ReplayBatch lacks provenance IDs, so caller must pair models/replay from the same experiment; widths/dtypes are validated here. Analytic modules must obey cell-local/stateless contracts. Optimizer exceptions are not rolled back and may leave partial mutations; counters count completed calls. TASK-35 calibration, TASK-36 collection/audit integration and TASK-38 atomic resume remain out of scope. The implementation plan matches delivery; toy settings are not production defaults.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented reusable terminal critic/actor updates with explicit independent Adam settings, shared-batch critic-first ordering, detached replay inputs, diagnostics, successful counters and exception-safe freeze/partial-failure reporting. Documented interfaces and approved D15 choices. Verified 35 focused learner cases, 300 relevant regression tests, all 497 Python tests with a fresh matched extension/runner, and 29 CTest checks. Test settings remain separate from production calibration; collection and atomic resume are not implemented.
<!-- SECTION:FINAL_SUMMARY:END -->
