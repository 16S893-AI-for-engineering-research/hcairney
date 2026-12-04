---
id: TASK-018
title: Implement critic-only terminal regression
status: Done
assignee:
  - '@openai'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-28 05:17'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-017
  - TASK-007
references:
  - implementation_plan.md
  - docs/replay.md
  - src/channel_sgs/contracts.py
  - src/channel_sgs/replay.py
type: task
ordinal: 18000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.3. Source: implementation_plan.md §§4, 6–7, and §8 Stage 4.

The critic fits executed actions to fixed terminal returns, not bootstrap targets. Own independent critic model/optimizer and critic-only update API. Exclude actor optimization and CFD.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Fit equal-row MSE Q(critic_obs, stored executed action) versus fixed terminal return using independent critic parameters and Adam optimizer (starting lr 1e-3, betas [0.9,0.999], eps 1e-8, zero weight decay, no gradient clipping or return rescaling); never reconstruct actions or change labels.
- [x] #2 Honor the configurable resolved critic network and all five feature schemas, including action-dependent Q(eta,a). Use optional CPU PyTorch, float64 learner/optimizer state, exact widening of stored float32 values, independent seeded initialization and the agreed RANS-style hidden/head initialization.
- [x] #3 Verify exact analytic MSE, coefficient gradients and first Adam step; bounded known-function polynomial fitting and action derivatives; real-network manufactured fitting with held-out points, both activations, configurable architecture and all-schema shape/gradient coverage. Actor parameters/state and supplied batches remain unchanged.
- [x] #4 Detach fixed training inputs at the update boundary while preserving action differentiation in critic forward for TASK-019. No solver differentiation, target networks, next-state, discount recursion or bootstrap endpoint requirements exist.
- [x] #5 Expose one supplied batch to exactly one critic optimizer step with diagnostics and serialized resolved settings. Validate shapes/dtypes/contracts and reject nonfinite failures; no internal sampling, minibatch splitting, repeated fitting, actor updates or scheduling (TASK-020).
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review current replay/contracts and actor handoffs; preserve existing uncommitted changes.
2. Test-first implement optional CPU float64 configurable critic with isolated initialization, differentiable action forward and serialized settings.
3. Test-first implement one supplied-batch Adam step with exact float32 widening/detachment, strict validation, diagnostics and stop-for-review finite failure behavior.
4. Verify analytic gradients/first Adam step, polynomial and actual-network bounded fits, all schemas/activations, RNG and actor/input isolation.
5. Document API/settings/failure boundaries and successor handoff; run bounded focused/full/base-isolation checks. Budget: one numerical thread, <=300s per command, <=10min total tests, <=2GiB memory, <100MiB outputs; no GPU/solver/CFD/long runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification (requirements only; implementation not authorized by this update)

Purpose and existing handoff
- TASK-018 adds a local predictor Q(critic observations, executed action) of fixed completed-episode returns. TASK-016 owns admission; TASK-017 already supplies owned CPU float32 ReplayBatch arrays with separate actor/critic observations, executed actions and row-aligned fixed terminal labels. Review src/channel_sgs/replay.py, docs/replay.md, src/channel_sgs/contracts.py and prerequisite handoffs again before implementation.
- Minimize equal-row mean squared error mean((Q(critic_obs, stored_executed_action)-fixed_return)^2). Never reconstruct actions from the current actor, recompute observations, relabel returns, add automatic volume weights or change return scaling. No target networks, next-state inputs, discount recursion or bootstrap endpoints.
- The critic is a local surrogate for whole-policy episode performance. Correct regression and toy gradients do not establish causal cell sensitivities, CFD stability or physical validity; rows sharing an episode are not independent policy evaluations.

Architecture, precision and initialization
- Build from the resolved observation/action contract, honoring configurable hidden widths/depth and relu/tanh activation. Support pi5, pi10, pi5_eta, pi10_eta and eta critic observations. Concatenate critic observations followed by the separate scalar action argument; output one linear scalar. Coordinate-only means Q(eta,a), not Q(eta); current defaults give 2->8->8->1 ReLU.
- Use optional CPU PyTorch support, retaining the dependency-free base package. Critic parameters and optimizer state are float64; widen recorded float32 observations/actions/labels exactly, without recomputation, adaptive normalization or additional scaling. Learner owns tensor conversion; replay remains unchanged.
- Agreed initialization follows the inspected RANS critic: ReLU hidden weights Kaiming uniform fan_in; tanh hidden weights Xavier uniform gain 5/3; hidden biases zero; output weights Xavier uniform gain 1; output bias zero. This supersedes the earlier suggestion of small output weights: the SGS actor-pretraining gain 0.01 is not the critic rule.
- Use an explicitly configured independent critic initialization seed/local generator without consuming actor, exploration, replay or global RNG streams. No actor-weight or pretraining-optimizer transfer. Exact default seed is a routine implementation choice to document and serialize. Nonzero output weights permit immediate hidden-layer gradients and initial action sensitivity but do not guarantee useful sensitivity.

Optimizer and one-batch update interface
- Independent critic Adam optimizer: starting learning rate 1e-3, betas [0.9,0.999], epsilon 1e-8, weight decay 0, no gradient clipping, unchanged return scale. Learning rate remains configurable. These are starting settings, not validated SGS tuning. The earlier 1e-4 critic proposal is superseded; that value matches actor pretraining rather than the inspected RANS terminal-critic settings.
- One caller-supplied batch means exactly one critic optimizer step. Return useful diagnostics such as loss, gradient norm and update count; exact diagnostic fields/module layout are routine implementation choices to record.
- No internal replay sampling, hidden minibatch splitting, repeated fitting until a threshold, warmup decision, actor update or actor/critic scheduling. Explicit caller/test loops may repeat the one-step call. TASK-020 owns batch-size defaults, warmup, update counts/order/ratios and scheduling; TASK-019 owns actor optimization.
- Validate nonempty aligned shapes, expected dtypes/contracts and finite values; prevent accidental broadcasting. Reject nonfinite loss/gradients/parameters rather than silently continuing. Define and document failure behavior during implementation.

Gradient boundary and actor isolation
- Detach fixed recorded observations/actions/returns at the critic-update boundary so no upstream/solver graph receives gradients. Do not detach the action unconditionally inside the critic forward function or disable differentiation there.
- Forward must preserve differentiation with respect to its action argument for TASK-019. Later actor updates hold critic weights fixed while differentiating through Q to the actor action and actor parameters; clipping retains the existing zero derivative at and outside bounds. No differentiation through CFD is introduced.
- Critic initialization/update must neither share nor modify actor parameters or optimizer state. Tests should establish actor isolation; no actor update implementation is added here.

Agreed bounded verification
- Exact analytic check: use a small known critic such as Q(eta,a)=b+w_eta*eta+w_a*a and a fixed batch; compare MSE, every coefficient gradient and the first Adam update against hand calculations. Verify stored executed actions are used, input arrays remain unchanged, actor weights/state are unchanged and exactly one step occurs.
- Known-function learning: use an exactly representable polynomial toy critic for R(eta,a)=0.2*eta-(a-0.3)^2, with actions inside the resolved SGS bounds. An explicit bounded test loop fits fixed labels; check known coefficients and dQ/da=-2*(a-0.3). Do not import RANS action bounds or use actor movement toward the optimum as a TASK-018 completion requirement; actor/combined-loop verification belongs to TASK-019/020.
- Actual-network smoke: also fit a small manufactured fixture using the real configurable critic. Include different actions at identical observations so ignoring action cannot solve the fixture, fixed training/held-out points, explicit error tolerances and bounded update counts; exercise both relu/tanh and non-default architecture settings. Cover all five critic schemas with shape/gradient tests and compare action gradients with finite differences away from ReLU corners.
- Cover invalid shapes/broadcasting, nonfinite inputs/loss/gradients/parameters, detached training inputs, independent seeded initialization and RNG streams, input mutation isolation and actor isolation. Toy-specific fit settings may differ from starting run settings if explicit and serialized/documented; toy success does not calibrate production hyperparameters.
- Announce/document CPU time, threads, memory and smoke-update limits before execution. No GPU, solver build, CFD, acquisition or long training is authorized by this clarification. Production tuning, longer budgets, full checkpoint/restart, live integration and scientific validation remain later work, not blockers to this infrastructure task.

Read-only reference inspection and readiness
- Inspected ../channel_rans/python/channel_rans/models.py (hidden/head initialization), learner.py (independent explicit Adam and terminal-only steps), tests/python/test_learner.py (exact MSE/gradients, isolation and representable quadratic fit), calibration.py and representative configs (critic rates commonly 1e-3, calibration also 3e-3). Treat reference projects as inspection-only: no imports, links, edits or copied implementation, and no transfer of RANS coefficient/bound/scaling conventions.
- No further scientific or architectural decisions currently block implementation. Module names, default independent seed, diagnostic fields, deterministic test tolerances and bounded execution budgets are implementation responsibilities to resolve and record explicitly. Serialize run-affecting choices for successor tasks.
- This update changes task requirements only. Leave To Do, unassigned, all acceptance/DoD items unchecked; no implementation plan, source changes, test execution, completion or later milestone verification is claimed. Pick up implementation only on a separate user request.

Implemented src/channel_sgs/critic.py and test-first tests/test_critic.py. Baseline replay/actor:44 passed/4.33s; initial missing-module red confirmed; focused expanded suite:138 passed/10.59s. Critic uses independent default seed18, RANS-style initialization, CPU float64 model/all Adam state, exact detached owned float32 widening, one caller batch/one step and diagnostics. Polynomial fixture initially missed fixed coefficient tolerance at lr.03; explicit fixture lr.01 passes unchanged tolerances and 2500-step ceiling. Defaults remain lr.001; real-network fixture lr.01/800steps per activation. Validation failures before computation are retryable; computation/nonfinite failures latch stop-for-review, no rollback. No actor/sampling/scheduling/solver scope added. Documentation and final regression underway.

Completed authorized infrastructure work. Changed paths: src/channel_sgs/critic.py, tests/test_critic.py, docs/critic.md, docs/critic-validation.md, README.md; task metadata updated only through CLI. Preserved prerequisite changes; no reference/smarties/solver edits.
Resolved API: build_critic(contract, seed=18); CriticLearner(critic, CriticSettings(learning_rate=1e-3)); update(batch) returns pre-step loss/gradient_norm, successful update_count and rows. Entire resolved contract validated; five schemas and configurable relu/tanh dense widths/depth; concatenate observations then separate action, linear scalar head. Independent local torch CPU Generator seed18; ReLU Kaiming fan_in / tanh Xavier gain5/3, output Xavier gain1, all biases zero. CPU float64 model and every Adam state tensor including step; betas[.9,.999], eps1e-8, zero decay, foreach=False, no clipping/rescaling. Settings JSON includes complete contract, model class, seed/init/RNG, optimizer/conversion/objective/failure rules and runtime/thread metadata. Local resolved starting/fixture settings persisted in evidence/task018/resolved-settings.json.
One supplied batch means exactly one step, no sampling/splitting/repeated fitting/scheduling/actor optimization. Recorded CPU float32 arrays/tensors are strictly validated, detached and owned/widened exactly; stored executed actions and fixed labels unchanged. Actor observations validated but not used. Forward preserves action differentiation. Batch schema identity must be ensured by caller using the same admission contract; dimensions alone cannot establish semantics. Input-validation errors retryable without state changes; any computational failure latches failed=True/stop-for-review, no rollback or subsequent updates. A failed post-step may already have changed weights/moments; no checkpoint/restart claim.
Verification: baseline replay/actor44 passed/4.33s. Initial test-first missing-module failure confirmed. Final resource-wrapped focused command and full suite in evidence/task018/final-tests.txt: tests/test_critic.py tests/test_replay.py tests/test_actor_pretraining.py tests/test_actor_workflow.py =>138 passed/10.29s including53 critic cases; full pytest =>932 passed/182 existing native opt-in skips/30.40s. Final isolated wheel scripts/check_isolation.sh =>exit0,762 passed/213 optional skips/6.17s test time; critic intentionally skipped without PyTorch, not base-environment critic verification. pip check, AST parse and git diff --check pass. Exact commands/results/budgets and fixture settings: docs/critic-validation.md. Python3.13.13/NumPy2.5.4/PyTorch2.14.1+cpu; scoped Conda LD_PRELOAD workaround only in local CPU commands. One numerical thread, <=300s per command/<=10min total tests, 2GiB virtual-memory ceiling, generated evidence108KiB; within declared resource boundary.
Independent checks: exact linear MSE/every coefficient gradient/first Adam step and populated actor optimizer isolation; fixed polynomial2500 updates at lr.01 with coefficient atol2e-5/action-derivative atol3e-5; actual [12,9] MLP800 updates per relu/tanh at lr.01 with trainRMSE<.01/heldRMSE<.015; all schemas, [7,5,4], init draws, finite differences, finite-failure injection and real admission/replay handoff. Polynomial initial lr.03 missed fixed tolerance; changed fixture lr only, no tolerance/update-ceiling relaxation; production default remains .001.
Implemented/small-CPU-test verified: all in-scope criteria. Long-run verified:none. No in-scope blocked check. GPU/CharLES/CFD/native executable/live/checkpoint/production tuning/scientific qualification not performed; existing native tests unavailable without configured executables. No expensive run deferred for this infrastructure task, hence no fabricated production config/launch/resume command. Any future expensive execution requires explicit approval and owning-task configuration/resources/commands/artifacts/success checks. TASK-019 actor optimization and TASK-020 scheduling remain unstarted; no later milestone gate or physical-validity claim.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented optional configurable CPU float64 fixed-terminal critic regression, isolated seed18 initialization, exact detached float32 widening, one supplied-batch Adam step with diagnostics/serialized settings and stop-for-review failure handling. Forward retains action differentiation; no actor updates or scheduling added. Verified 53 critic cases, 138 focused tests and 932 full tests (182 existing native skips); dependency-free wheel passes 762 tests with optional modules skipped. API and reproducible bounded evidence: docs/critic.md and docs/critic-validation.md. No long-run, GPU/CFD, restart or physical-validation claim.
<!-- SECTION:FINAL_SUMMARY:END -->
