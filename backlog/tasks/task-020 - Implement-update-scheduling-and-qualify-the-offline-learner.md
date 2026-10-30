---
id: TASK-020
title: Implement update scheduling and qualify the offline learner
status: Done
assignee:
  - '@assistant'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-30 02:06'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-019
references:
  - implementation_plan.md
  - docs/replay.md
  - docs/critic.md
  - docs/actor-learning.md
  - src/channel_sgs/replay.py
  - src/channel_sgs/critic.py
  - src/channel_sgs/actor_learning.py
type: task
ordinal: 20000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.5. Source: implementation_plan.md §6; §8 Stage 4; §9, and §8 Stage 4.

Compose independently verified update APIs into an explicit configurable training schedule. Own replay warmup, batch/update counts, order and learner diagnostics. Exclude live CFD and transport.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Preserve independent critic-only and actor-only APIs. Expose an explicit caller-requested configurable training cycle; starting schedule is exactly 8 critic updates followed by 1 actor update, with no hidden extra steps or automatic episode-insertion trigger.
- [x] #2 Enforce configurable replay readiness with a starting minimum of 8 complete retained episodes. Below threshold return not-ready with current/required counts and do not sample or change models. Reject replay capacity below the configured minimum.
- [x] #3 Use one configurable common batch size, starting at 256 rows, and a fresh Replay.sample call before every optimizer step. Preserve uniform-episode-then-uniform-row sampling with replacement and existing equal-row losses; do not deliberately reuse critic batches for actor updates. A ready default cycle makes exactly 9 sample calls.
- [x] #4 Report pre-step losses and gradient norms; retained episode and distinct behavior-policy counts; distinct episodes represented per batch; sampled policy-age minimum/mean/maximum relative to an explicit caller-supplied current base-actor version; signed mean and mean absolute critic dQ/da at current clipped actor actions; and separate lower/upper actor saturation fractions. Document measurement timing and scope; diagnostics must not alter training gradients, optimizer state or sampling RNG, and must not treat rows as independent policy evaluations.
- [x] #5 Stop a failed cycle immediately for review, reporting successful steps already completed. Do not retry, silently skip failures or claim rollback/all-or-nothing behavior. Preserve the underlying learners' validation-versus-computation failure rules and prevent automatic continuation after a failed cycle.
- [x] #6 Bounded deterministic integration tests cover actual admission/replay handoff, all 10 actor/critic observation pairings and all 3 return assignment modes with both absolute/squared errors; verify readiness, exact configured order/counts, fresh sampling, actor/critic parameter and optimizer isolation, diagnostics and partial-cycle failure stopping.
- [x] #7 A bounded known-optimum combined-learning test fits a critic from replay data and then uses that learned critic under the configured schedule to improve an interior-start actor toward a known interior action optimum. Independently check critic predictions/action derivatives on fixed held-out points and improvement in the true toy objective, not only predicted return. Use an exactly representable critic for the primary correctness fixture plus a small real-network smoke test; separately verify saturated zero-direct-gradient behavior.
- [x] #8 Serialize resolved replay/sampling, readiness, batch, schedule, optimizer, diagnostic and run-affecting test settings. Tests run without CFD or reference-project dependencies and preserve the optional CPU PyTorch/dependency-free base-package boundary. Settings metadata is not a checkpoint/restart implementation.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review prerequisite handoffs and current admission/replay/learner APIs; retain optional dependencies.
2. Test-first add offline_learning.TrainingSettings/OfflineLearner with explicit resolved sequence, replay contract checking/readiness, fresh sampling, pre-step diagnostics and partial-cycle stop-for-review exceptions. Preserve standalone APIs.
3. Bounded tests: real admission across 10 pairings x 6 objectives, schedule/readiness/isolation/RNG/diagnostics/faults, exactly representable learned quadratic plus real-network combined smoke and separate saturation.
4. Persist settings and fixture budgets/tolerances; document timing/failure/successor contracts; run focused/full/base-isolation checks and finalize verified scope only.
Budget before tests: CPU only, one numerical thread, <=300s/command, <=10min total test execution, <=2GiB virtual memory, <10MiB evidence; no GPU/solver/CFD. Fixture seeds replay0/critic18; quadratic lr.01 critic/.01 actor, <=3000 critic-only warm fit steps then <=250 cycles of 8critic/1actor, optimum.3 from.1, held prediction atol2e-4/derivative atol2e-3/action atol.003/true gain>.038. Actual tanh [12,9] network smoke <=1600 critic warm steps and <=150 combined cycles, held RMSE<.015/derivative RMSE<.1/action distance<.06/true gain>.03. Saturation fresh optimizer zero direct gradient. These are toy-specific settings, not production tuning.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification (requirements only; implementation not authorized by this update)

Purpose and boundaries
- TASK-020 is the offline training coordinator and combined qualification gate for existing admission/replay (TASK-016/017), critic-only updates (TASK-018) and actor-only updates (TASK-019). Read current code and prerequisite handoffs before implementation: src/channel_sgs/{admission,replay,critic,actor_learning}.py and docs/{episode-admission,replay,critic,actor-learning}.md.
- A caller explicitly requests one cycle, for example run_cycle(). TASK-022 later owns automatic invocation after a newly admitted training episode is inserted and duplicate-safe triggering. Do not add that live trigger here.
- Exclude live CFD/transport, artifact acquisition, full checkpoint/restart, production tuning and scientific qualification. Reference projects remain inspection-only; legacy smarties unchanged.

Agreed starting settings
- Minimum retained complete episodes: 8. This is replay readiness, not CFD warmup. Report not-ready below threshold without sampling or model changes. Configured replay capacity must be at least the configured minimum.
- Common batch size: 256 rows. Every optimizer step samples a fresh batch, including actor steps. Default cycle: 8 critic steps, then 1 actor step; exactly 9 sample calls / 2304 sampled positions, not necessarily distinct rows. Keep counts/order configurable and serialize the resolved sequence.
- Sampling remains independent uniform episode then uniform row, with replacement for every batch position. Episodes have equal expected representation regardless of row count; neither exact per-batch balance nor unique rows is promised. No extra balancing/volume weighting. With 8 episodes and 256 positions, each episode contributes 32 positions on average.
- Critic updates use stored executed actions and fixed terminal labels. Actor updates use current proposed clipped actions and only the independently recorded actor/critic observations, not stored actions/labels as targets. Keep separate update APIs usable.
- Existing independent retained CPU float64 Adam optimizers remain unchanged: starting critic lr 1e-3, actor lr 1e-4; betas [.9,.999], eps 1e-8, no decay/gradient clipping/learning-rate schedule. No bootstrap/target networks/return rescaling or solver differentiation. Starting settings are not validated production tuning.

Diagnostics and interpretation
- Critic loss: fit to recorded returns, not proof of useful gradients/generalization. Actor loss: predicted quality under the current changing critic, not measured CFD improvement. Gradient norms: stalled or unusually strong learning signals, not proof of correctness.
- Episode sampling is balanced in probability already. Diversity reporting is visibility, not another balancing rule: retained episode count, unique sampled episode count per batch and distinct retained behavior identities. Multiple episodes can share a policy and are not necessarily independent evaluations; do not add automatic diversity thresholds or warnings about ordinary sampling variation.
- Policy age uses existing episode base versions and an explicit current version supplied by the caller. Report sampled min/mean/max; do not silently equate a base version to an optimizer step or interpret age as measured policy distance.
- Report signed mean and mean absolute dQ/da at the current actor's clipped actions to expose critic action dependence and direction/magnitude of guidance. These derivatives are surrogate predictions, not causal physical cell sensitivities.
- Report separate fractions of raw actor outputs at/below the lower bound and at/above the upper bound. Clipping derivative remains zero at/outside bounds; do not introduce escape penalties or alternative gradients. Saturation does not itself prove a bad policy.
- Use clearly documented pre-step measurements for relevant steps. Additional diagnostics must preserve gradients, optimizer/model state and sampling RNG. Exact result field names and grouping/timing details are implementation choices to record; no automatic schedule adaptation or stopping thresholds.

Failure contract
- Stop immediately on a failed cycle, expose which critic/actor steps succeeded and do not run remaining steps. No automatic retries, skipping, rollback or transactional cycle guarantee. Completed updates remain completed; a post-step failure may already have modified state.
- Preserve existing underlying learner semantics: input-validation errors are mutation-free and retryable only by deliberate caller action after diagnosis; computation/nonfinite failures latch stop-for-review. The coordinator must not automatically continue after either failure.

Bounded combined verification
- Objective: prove that a critic learned from replay supplies a sufficiently correct signal for actor improvement on a known synthetic problem, through the actual configured schedule. Existing standalone tests are not enough: TASK-019 used a fixed analytic critic rather than learning one in the combined loop.
- Suggested primary fixture: observation-dependent offset - (action - a_star)^2, with a_star strictly inside configured SGS bounds, an interior actor start and recorded actions on both sides of a_star. Use an exactly representable critic for strong numerical checks and a separate bounded actual configurable-network smoke test.
- Check held-out predictions and dQ/da against the independent known function, actor movement toward a_star and improvement of true toy return. Separately demonstrate saturated zero-direct-gradient behavior. Test warmup/no mutation, exact order/counts/fresh sample calls, critic-step actor isolation, actor-step critic/optimizer isolation, and injected partial-cycle failures.
- Keep manufactured quadratic-learning fixtures distinct from valid synthetic episode/return-assignment fixtures. Do not claim arbitrary quadratic labels came from the physical return calculator. Exercise real admission/replay and all 10 observation pairings x all 3 assignments (local_bin/global_equal_bin/global_volume) x both errors (absolute/squared) through bounded integration coverage; each case need not repeat a lengthy convergence run. Never silently mix objectives within one replay run.
- Before running, record seeds, exact tolerances, update ceilings, fixture learning rates and CPU threads/time/memory/output limits. Toy-specific settings may differ from starting defaults but must be explicit and serialized. No GPU/solver/CFD or expensive runs are authorized; any longer run needs separate approval and its owning-task handoff.

Readiness and next-session handoff
- No further major design decisions block implementation. Routine choices: module/function/result names, configuration integration and persistence location, explicit resolved schedule representation, seeds/tolerances/test ceilings and resource budget. Resolve and record them before executing tests; preserve prerequisite contracts and optional dependency boundaries.
- Qualification means implemented and small-test verified offline machinery, not useful physical gradients, CFD stability, deployment parity, long-run convergence or scientifically valid improvement. Record unavailable checks and distinguish implemented/small-test verified/long-run verified/blocked.
- This update records the conversation only. Leave To Do, unassigned, acceptance criteria and Definition of Done unchecked; no implementation plan or completion claim. No source changes or numerical tests performed for TASK-020. Implementation requires a separate user request.

Implemented optional offline_learning coordinator plus Replay.contract; initial missing-module red and readiness/order green confirmed. Expanded bounded tests now cover real admission across 60 objective/schema combinations, default nine fresh sample calls, pre-step guidance/saturation and exact state/RNG isolation, standalone parameter/optimizer isolation, mixed policy ages/diversity, invalid versions, partial validation/computation/post-step/sampling/diagnostic failures and latched cycle stopping. Focused 294 passed/36.13s (86 coordinator cases). Combined polynomial and actual tanh critic/actual actor smoke passed original ceilings/tolerances; fixtures strictly separate manufactured quadratic arrays from physical-return admission tests. No tolerance or update-ceiling relaxation; fixed test helper argument target_mean and fault injection timing. Documentation/final regressions pending.

Completed authorized implementation. Changed paths: src/channel_sgs/offline_learning.py, src/channel_sgs/replay.py, tests/test_offline_learning.py, tests/fixtures/offline-learning-settings.json, docs/offline-learning.md, docs/offline-learning-validation.md, docs/replay.md, docs/actor-learning.md, README.md. No reference/smarties/native/dependency changes. Local ignored evidence/task020 holds raw red/baseline/intermediate/final logs, full combined resolved settings/results, pip check and final source hashes (~192KiB).
Resolved API: OfflineLearner(replay, CriticLearner, ActorLearner, TrainingSettings), run_cycle(current_base_actor_version=explicit) and CycleFailure.result/__cause__. Exact compatible admission contracts via new detached Replay.contract; same critic object in both independent learners. Default minimum8 complete retained episodes, common batch256, tuple8critic+1actor; configurable nonempty sequence permits critic-only/actor-only stages. Capacity below minimum rejects. Valid below-threshold request returns not_ready without sampling/mutation. Default ready cycle exactly9 fresh Replay.sample calls, 2304 positions; existing with-replacement episode-then-row sampling/equal-row losses unchanged. No insertion/live trigger.
Per-step pre-update diagnostics: existing pre-step loss/norm/count/rows; sampled distinct episodes and row-weighted policy-age min/mean/max; signed mean/mean absolute dQ/da at current clipped actor actions; separate raw <=lower/>=upper saturation fractions. Retained episode/policy diversity at entry. Guidance uses detached owned inputs and autograd.grad only for detached actions, preserving parameter gradients/flags/optimizers/RNG. Deterministic side-effect-free row-local forwards required. Settings property serializes full replay/learner optimizer/contract/runtime/sequence/readiness/diagnostic/failure rules; test JSON serializes seeds, grids, ceilings, tolerances, rates and resource limits. No independent-row evaluation claim, automatic thresholds/adaptation, checkpoint or restart.
Failure report includes completed steps, zero-based failed step index/kind, validation/sampling/diagnostics/update phase and original exception. Coordinator latches on ANY failure, including retryable underlying validation; underlying learner rules unchanged. No later steps/retry/skip/rollback. Post-step failure can leave modified moments/weights without being a successful reported step. Diagnostic failures latch coordinator without pretending an underlying update occurred.
Final bounded focused command (see docs/offline-learning-validation.md for exact resource wrapper): tests/test_offline_learning.py tests/test_actor_learning.py tests/test_critic.py tests/test_replay.py =>296 passed/39.33s, including88 coordinator cases. Full pytest =>1135 passed/182 existing native opt-in skips/59.38s. scripts/check_isolation.sh =>exit0,762 passed/215 optional/native skips/6.45s test time on Python3.11.5; optional learner explicitly skipped without torch, not base-env numerical verification. pip check, AST parsing and git diff --check pass. Local Python3.13.13/NumPy2.5.4/torch2.14.1+cpu. One numerical thread, <=300s/command/<=600s total tests,2GiB virtual memory for numerical commands; within budget. Existing scoped LD_PRELOAD workaround not embedded in package.
Evidence covers actual admission/replay all10 pairings x3assignments x2errors; readiness/order/fresh samples; exact diagnostic versus direct-path state/RNG equality; populated actor/critic optimizer isolation; version/diversity/saturation; partial validation/forward/post-step/sampling/diagnostic failures, including nonfinite guidance/reductions. Primary manufactured exactly representable learned quadratic critic: toy lr.01 both optimizers,batch128,3000 critic-only cycles then250 default8:1cycles; held prediction RMSE1.05e-8/derivative3.22e-8 and final action.3000254 from.1 toward.3, independent true-objective gain passes>.038. Actual tanh[12,9]critic and ReLU[2]actor:1600 warm cycles+150 combined; held RMSE.00289/derivative.01777,action.2921709,true gain>.03. Primary also pointwise prediction atol2e-4/derivative atol.002; no tolerance/ceiling relaxation. Fresh saturated actor separately verifies zero direct gradient despite learned inward guidance. Manufactured helper replaces ALL replay arrays/objective only in tests; arbitrary quadratic labels are not claimed to come from physical admission/return calculation.
Implemented/small-CPU-test verified: all in-scope criteria. Long-run verified:none; no in-scope blocked check. GPU/CharLES/CFD/live/deployment parity/production tuning/scientific qualification/checkpoint/restart not run or established. No expensive run deferred by this infrastructure task; no fabricated production launch/resume configuration. Future expensive work requires explicit approval and its owning task configuration/resources/budget/commands/artifacts/success checks. TASK-022 owns duplicate-safe automatic cycle invocation; no later milestone/scientific gate claimed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented explicit configurable offline training cycles with replay readiness, fresh per-step sampling, pre-step guidance/diversity/age/saturation diagnostics, serialized settings and partial-failure stop-for-review reports. Independent critic/actor APIs preserved. Verified88 coordinator cases,296 focused tests and1135 full tests (182 existing native skips); dependency-free wheel762 passed/215 optional skips. Learned representable quadratic and actual-network combined smoke independently improve true toy objective; no physical/GPU/CFD/long-run/restart claim. Contracts, exact bounded commands and successor handoff: docs/offline-learning.md and docs/offline-learning-validation.md.
<!-- SECTION:FINAL_SUMMARY:END -->
