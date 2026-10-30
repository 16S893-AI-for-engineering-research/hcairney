---
id: TASK-020
title: Implement update scheduling and qualify the offline learner
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-30 01:54'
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
- [ ] #1 Preserve independent critic-only and actor-only APIs. Expose an explicit caller-requested configurable training cycle; starting schedule is exactly 8 critic updates followed by 1 actor update, with no hidden extra steps or automatic episode-insertion trigger.
- [ ] #2 Enforce configurable replay readiness with a starting minimum of 8 complete retained episodes. Below threshold return not-ready with current/required counts and do not sample or change models. Reject replay capacity below the configured minimum.
- [ ] #3 Use one configurable common batch size, starting at 256 rows, and a fresh Replay.sample call before every optimizer step. Preserve uniform-episode-then-uniform-row sampling with replacement and existing equal-row losses; do not deliberately reuse critic batches for actor updates. A ready default cycle makes exactly 9 sample calls.
- [ ] #4 Report pre-step losses and gradient norms; retained episode and distinct behavior-policy counts; distinct episodes represented per batch; sampled policy-age minimum/mean/maximum relative to an explicit caller-supplied current base-actor version; signed mean and mean absolute critic dQ/da at current clipped actor actions; and separate lower/upper actor saturation fractions. Document measurement timing and scope; diagnostics must not alter training gradients, optimizer state or sampling RNG, and must not treat rows as independent policy evaluations.
- [ ] #5 Stop a failed cycle immediately for review, reporting successful steps already completed. Do not retry, silently skip failures or claim rollback/all-or-nothing behavior. Preserve the underlying learners' validation-versus-computation failure rules and prevent automatic continuation after a failed cycle.
- [ ] #6 Bounded deterministic integration tests cover actual admission/replay handoff, all 10 actor/critic observation pairings and all 3 return assignment modes with both absolute/squared errors; verify readiness, exact configured order/counts, fresh sampling, actor/critic parameter and optimizer isolation, diagnostics and partial-cycle failure stopping.
- [ ] #7 A bounded known-optimum combined-learning test fits a critic from replay data and then uses that learned critic under the configured schedule to improve an interior-start actor toward a known interior action optimum. Independently check critic predictions/action derivatives on fixed held-out points and improvement in the true toy objective, not only predicted return. Use an exactly representable critic for the primary correctness fixture plus a small real-network smoke test; separately verify saturated zero-direct-gradient behavior.
- [ ] #8 Serialize resolved replay/sampling, readiness, batch, schedule, optimizer, diagnostic and run-affecting test settings. Tests run without CFD or reference-project dependencies and preserve the optional CPU PyTorch/dependency-free base-package boundary. Settings metadata is not a checkpoint/restart implementation.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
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
<!-- SECTION:NOTES:END -->
