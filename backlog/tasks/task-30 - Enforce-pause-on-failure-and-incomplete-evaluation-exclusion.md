---
id: TASK-30
title: Enforce pause-on-failure and incomplete-evaluation exclusion
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 04:00'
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
- [ ] #1 Returned convergence failures, including exhausted solver budgets, stop the scripted command with a nonzero exit and explicit failure summary after preserving available evidence. Success retains a zero exit. Document and test the Python evaluation API outcome/error contract; neither interface automatically retries or continues after failure.
- [ ] #2 Configuration and programming errors stop explicitly and are not relabelled as numerical failures or external interruptions, nor converted to penalty targets. Genuine external interruption leaves incomplete evidence with no accepted score. Work not returned by the solver is explicitly unavailable, not fabricated.
- [ ] #3 Failed invoked solves retain evaluation/realization/attempt identities, input and settings provenance, failure reasons, available diagnostics and solver-work counters, and consume the declared evaluation-attempt budget. Any unfinished profile is debugging-only; pre-solve rejection must not invent a solver invocation or work.
- [ ] #4 Failed, interrupted or unpublished evaluations expose no accepted profile metrics, terminal training returns, equilibrium cell records or eligible replay group. Existing all-required-realizations validation rejects successful-subset admission and fabricated equilibrium records; a failed evaluation cannot qualify for later policy promotion.
- [ ] #5 Evidence-write or publication errors stop explicitly without exposing a valid group or claiming successful publication. Already written history is retained without overwrite, automatic repair or retry; report any inability to save evidence honestly and preserve the original solve/error context where available.
- [ ] #6 Focused tests cover real convergence-budget exhaustion, injected programming errors, invalid configuration, external interruption and evidence-storage failure. Invocation counts and unchanged policy/settings demonstrate no extra solve, redraw-until-success, automatic noise backoff, actor reset or other recovery. Reuse existing record rejection tests where sufficient; do not implement exploration solely for testing.
- [ ] #7 Document Section 6.8 stop/exclusion interpretation: Phase 7a finite-action failure targets do not authorize penalty training. Outcome handling is documented for reuse by later selection/learner work. Persistent pause controls, recovery-boundary records/authorization, selection implementation, live replay, optimizers and checkpoint/resume are out of scope.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Document command exit behaviour, Python outcome/error handling, error versus interruption classification, evidence/budget accounting, storage-failure limitations and the deferred learner/selection/recovery handoff.
- [ ] #2 New focused automated tests and relevant existing scripted, record/storage, configuration and solver tests pass; record exact commands and results. Include actual numerical budget-exhaustion evidence, not only mocked solver failures.
- [ ] #3 Implementation preserves existing success behaviour and record/action contracts. If correct error classification requires a significant record-format or scope change, obtain review before implementing that change.
- [ ] #4 Run git diff --check, review changes for unintended scope expansion, and record implementation decisions and verification evidence. Check acceptance criteria only after verification; tests are software/numerical integration evidence, not physical-model validation.
- [ ] #5 The recorded implementation plan matches delivered work, with no recovery controller or learner added. Document responsibility of later learner/selection tasks to enforce pause/review; preserve failed history and initial exclusion policy.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Planning only; no source changes authorized by this update.

1. Inspect the completed TASK-29 runner/API, TASK-28 record validation/storage, existing failure tests and documentation. Map each criterion to existing coverage and specific gaps; reuse current safeguards rather than duplicating them. Confirm no unresolved user-level decision blocks implementation.
2. Establish the command/Python outcome contract and classify returned numerical failures, configuration/programming errors and genuine interruption using existing project conventions. Check record support before changing exception handling. Bring any significant record-format or scope change back for review; do not mislabel errors simply to fit a record schema.
3. Add failing focused tests for identified gaps: real solver-budget exhaustion, injected solver/programming errors, pre-solve configuration rejection, interruption and storage/publication errors. Assert exits/API outcomes, retained evidence, truthful unavailable counts, no early eligibility and exact solver invocation counts. Reuse existing partial-group/fabricated-record rejection tests where adequate.
4. Make the smallest runner/record-handling changes needed to pass those tests. Preserve pre-work logging and existing success behaviour; distinguish errors from interruption, retain original error context, save available diagnostics/work honestly and stop without automatic retries or recovery. Do not add a persistent pause controller, exploration, learner or selection implementation.
5. Verify failure/incomplete/unpublished exclusion through finalized records and persisted reloads where publication succeeds. Confirm failed attempts remain charged and debugging profiles cannot become equilibrium samples. For storage failures, retain existing history and report persistence limits rather than claiming evidence was saved.
6. Update scripted usage/failure documentation with command/API contracts, Section 6.8 interpretation and handoff to later learner/selection/recovery work. No penalty targets, successful subsets or automatic recovery are introduced.
7. Run focused and relevant regression tests plus an actual deliberately budget-exhausted solve; retain commands/results and evidence references. Run git diff --check and review the final scope. Verify criteria and Definition of Done only after implementation and objective checks.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User narrowed scope: because no learner exists yet, TASK-30 only needs clean run termination and failure/incomplete-result exclusion. Recovery-boundary records and authorization are not implementation blockers or deliverables. Future learner integration must retain the pause/review contract. TASK-29 remains the prerequisite. No code implemented in this scope update.

Conversation scope/plan update only: expanded acceptance criteria, added Definition of Done and implementation plan. No source edits or verification runs performed. TASK-29 is now completed, so its dependency no longer blocks this task. No outstanding user-level design decision blocks implementation; routine API/error/storage details should follow current conventions, with review required for significant record-format or scope changes. Task remains To Do; implementation has not been authorized by this planning-only request.
<!-- SECTION:NOTES:END -->
