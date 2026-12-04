---
id: TASK-30
title: Enforce pause-on-failure and incomplete-evaluation exclusion
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 04:05'
labels:
  - implementation
milestone: m-4
dependencies:
  - TASK-29
references:
  - implementation_guide.md
ordinal: 30000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.8; 7 Phase 7a.

Purpose: make the current scripted evaluation run stop cleanly on convergence failure, preserve attempts and diagnostics, and exclude failed or incomplete results from accepted scoring and later training/policy selection. The learner has not yet been implemented.

Agreed scope: no recovery-boundary record, continuation authorization, persistent learner pause controller or resume workflow is required in this task. Do not automatically retry or recover. Stop the current run with an explicit failure outcome. Later learner integration must enforce the guide's pause/review rule; recovery and resume controls are deferred to that work. This narrows present implementation scope, not permission to silently continue after failure.

Guide interpretation: the Phase 7a phrase finite-action failure targets conflicts with initial Section 6.8 policy. Follow stop/exclusion; failure scores are not training targets. Penalty-based replay remains deferred.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Returned convergence failures, including exhausted solver budgets, stop the scripted command with a nonzero exit and explicit failure summary after preserving available evidence. Success retains a zero exit. Document and test the Python evaluation API outcome/error contract; neither interface automatically retries or continues after failure.
- [x] #2 Configuration and programming errors stop explicitly and are not relabelled as numerical failures or external interruptions, nor converted to penalty targets. Genuine external interruption leaves incomplete evidence with no accepted score. Work not returned by the solver is explicitly unavailable, not fabricated.
- [x] #3 Failed invoked solves retain evaluation/realization/attempt identities, input and settings provenance, failure reasons, available diagnostics and solver-work counters, and consume the declared evaluation-attempt budget. Any unfinished profile is debugging-only; pre-solve rejection must not invent a solver invocation or work.
- [x] #4 Failed, interrupted or unpublished evaluations expose no accepted profile metrics, terminal training returns, equilibrium cell records or eligible replay group. Existing all-required-realizations validation rejects successful-subset admission and fabricated equilibrium records; a failed evaluation cannot qualify for later policy promotion.
- [x] #5 Evidence-write or publication errors stop explicitly without exposing a valid group or claiming successful publication. Already written history is retained without overwrite, automatic repair or retry; report any inability to save evidence honestly and preserve the original solve/error context where available.
- [x] #6 Focused tests cover real convergence-budget exhaustion, injected programming errors, invalid configuration, external interruption and evidence-storage failure. Invocation counts and unchanged policy/settings demonstrate no extra solve, redraw-until-success, automatic noise backoff, actor reset or other recovery. Reuse existing record rejection tests where sufficient; do not implement exploration solely for testing.
- [x] #7 Document Section 6.8 stop/exclusion interpretation: Phase 7a finite-action failure targets do not authorize penalty training. Outcome handling is documented for reuse by later selection/learner work. Persistent pause controls, recovery-boundary records/authorization, selection implementation, live replay, optimizers and checkpoint/resume are out of scope.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Document command exit behaviour, Python outcome/error handling, error versus interruption classification, evidence/budget accounting, storage-failure limitations and the deferred learner/selection/recovery handoff.
- [x] #2 New focused automated tests and relevant existing scripted, record/storage, configuration and solver tests pass; record exact commands and results. Include actual numerical budget-exhaustion evidence, not only mocked solver failures.
- [x] #3 Implementation preserves existing success behaviour and record/action contracts. If correct error classification requires a significant record-format or scope change, obtain review before implementing that change.
- [x] #4 Run git diff --check, review changes for unintended scope expansion, and record implementation decisions and verification evidence. Check acceptance criteria only after verification; tests are software/numerical integration evidence, not physical-model validation.
- [x] #5 The recorded implementation plan matches delivered work, with no recovery controller or learner added. Document responsibility of later learner/selection tasks to enforce pause/review; preserve failed history and initial exclusion policy.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse existing record/storage exclusions and unchanged v1 formats. Leave programming/configuration exceptions as explicitly documented incomplete evidence rather than falsely finalizing interruption records.
2. Add failing focused tests for exception classification and real command budget exhaustion, then minimally adjust runner handling.
3. Retain original exception and available result context on storage errors; write exclusive best-effort error artifacts, never repair or retry. Test invocation counts and unchanged inputs across failures.
4. Document command/API outcomes, Section 6.8 stop/exclusion and deferred learner/selection responsibilities.
5. Run scripted, record/storage, configuration and solver regressions, review diff and finalize against evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User narrowed scope: because no learner exists yet, TASK-30 only needs clean run termination and failure/incomplete-result exclusion. Recovery-boundary records and authorization are not implementation blockers or deliverables. Future learner integration must retain the pause/review contract. TASK-29 remains the prerequisite. No code implemented in this scope update.

Conversation scope/plan update only: expanded acceptance criteria, added Definition of Done and implementation plan. No source edits or verification runs performed. TASK-29 is now completed, so its dependency no longer blocks this task. No outstanding user-level design decision blocks implementation; routine API/error/storage details should follow current conventions, with review required for significant record-format or scope changes. Task remains To Do; implementation has not been authorized by this planning-only request.

Implemented stop/exclusion without changing record-v1. Returned nonconvergence keeps ineligible persisted outcomes; CLI adds failure reasons and uses exit 1. CLI success remains 0, configuration/programming/storage errors are explicit exit 2, KeyboardInterrupt exit 130. Programming exceptions now propagate unchanged with an open start and exclusive best-effort error artifact rather than being mislabeled external interruption. Constructor rejection precedes invocation logging. Error artifacts retain available returned results and explicitly unavailable unreturned work; storage failures add honest notes and interruption failures preserve original cause. No retry, settings/policy modification, controller, recovery, learner or selection added.
Reused existing complete-realization and fabricated-equilibrium rejection/storage tests. Publication/reload limitation documented: reload failure after a completed publication can retain a valid disk manifest, but returns no eligibility and claims no command success; no rollback or repair.
Verification: initial setup attempts with task25 venv failed for absent package/scikit-build-core/torch and staged task28 extension was stale (no geometry). Rebuilt with build/task-4-dev-venv/bin/python -m pip install --no-build-isolation --no-deps . and staged current sources plus freshly built Release extension under build/task30-check/package. Baseline scripted/records/storage: 95 passed. New tests first red: 13 failed; constructor slice red: 1 failed, 14 passed; final all Python: 318 passed, one existing CUDA-driver warning. Exact final command: PYTHONPATH=$PWD/build/task30-check/package TASK25_RUN_SOLVER=$PWD/build/task29-release/run_solver build/task-4-dev-venv/bin/python -m pytest tests/python -q. ctest --test-dir build/task29-release --output-on-failure: 29 passed. build/task-4-dev-venv/bin/python -m pytest tests/test_baselines.py tests/test_action_sensitivity.py tests/test_physical_target.py -q: 18 passed, 9 subtests. git diff --check passed. Logs in build/task30-check/{red,constructor-red,python-tests,ctest}.txt.
15 new focused checks include actual C++ budget exhaustion at 0 and 1 steps via command subprocesses (exit 1; one invocation/attempt; truthful 0/1 steps; null accepted metrics and no terminal returns), TypeError/ValueError/RuntimeError injection, invalid C++ configuration before work, interruption, result/start/finish/publication/reload storage faults and unsavable error evidence. Invocation counts and unchanged policy/settings verified; no fabricated noise testing.
Documentation: docs/task-30-stop-exclusion.md and updated docs/task-29-scripted-evaluations.md. Section 6.8 stop/exclusion governs; finite-action failure targets do not authorize penalty training. Later learner/selection must enforce pause/review and retain failed history; persistent controls/recovery/resume remain deferred. Final diff reviewed: runner, focused tests and docs only; no significant format/scope changes. Tests provide software/numerical integration evidence, not physical-model validation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented clean scripted stop/exclusion and truthful exception/evidence handling. Preserved success and v1 record/action contracts; no automatic recovery or learner added. Verified 318 Python tests, 29 standalone checks, 18 input/study tests plus 9 subtests and git diff --check. Actual zero/one-step budget exhaustion exits nonzero with saved ineligible evidence. Documented API/command handling, storage limits, Section 6.8 interpretation and later learner/selection pause-review responsibilities.
<!-- SECTION:FINAL_SUMMARY:END -->
