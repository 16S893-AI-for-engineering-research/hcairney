---
id: TASK-019
title: Implement actor-only deterministic policy-gradient updates
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-28 06:09'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-018
references:
  - implementation_plan.md
  - docs/critic.md
  - src/channel_sgs/critic.py
  - src/channel_sgs/actor_pretraining.py
  - src/channel_sgs/contracts.py
type: task
ordinal: 19000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.4. Source: implementation_plan.md §§4, 6, and §8 Stage 4.

Actor learning needs the critic action gradient without changing critic parameters. Own actor-only update API and clipping derivative behavior. Exclude update scheduling/live orchestration.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Actor loss is -mean(Q(critic_obs, clip(actor(actor_obs), configured float64 bounds))) with independent actor/critic observations. Receive an existing trainable base actor and replay batch; ignore stored actions/labels entirely, with tests proving they are not read or validated.
- [ ] #2 Create a fresh independent actor Adam optimizer when constructing the learner, retaining its state between calls. One supplied batch performs exactly one step (starting configurable lr 1e-4, betas [0.9,0.999], eps 1e-8, zero decay, no gradient clipping), using CPU float64 model/optimizer state and exact detached float32 observation widening. Expose diagnostics and serialized resolved settings; no sampling or scheduling.
- [ ] #3 Critic weights, optimizer state, existing gradients and original parameter flags remain unchanged while action gradients reach the actor; restore temporary flags on success/failure and reject shared actor/critic parameters.
- [ ] #4 Analytic loss/every actor gradient/first Adam step and finite differences away from clipping/activation corners verify correctness. Test clipping derivative 1 strictly inside and 0 at/outside both bounds, every supported observation pairing, configurable shapes and both activations.
- [ ] #5 A bounded fixed-analytic-critic known-optimum toy test verifies interior action movement, predicted-return improvement and recorded optimum tolerance across supported observation combinations; separately verify saturated zero-gradient behavior without claiming physical validity.
- [ ] #6 Validate only required observations/contracts; preserve inputs and unrelated RNG streams. Validation errors stop the call without state changes and permit deliberate corrected retry; computation/nonfinite failures latch stop-for-review with no rollback or further updates. Test invalid inputs, failure injection and critic-flag restoration.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review existing actor/critic/contracts/replay and prerequisite handoff; preserve optional dependency boundary.
2. Test-first add ActorLearner/ActorSettings: supplied base actor, independent fresh float64 Adam, independent observations, explicit endpoint-zero clipping, critic isolation and retryable validation/latched computation failure.
3. Verify analytic loss/every gradient/first step, finite differences across 10 observation pairings and both activations/configurable shapes, ignored fields, isolation/faults and bounded known-optimum movement.
4. Document API/resolved settings and exact bounded evidence; run focused/full/base-isolation checks and finalize only verified scope.
Budget: one numerical thread, <=300s/command, <=10min total test time, <=2GiB virtual memory; no GPU/solver/CFD. Fixed seeds 7/18/32; exact arithmetic atol1e-16 rtol1e-14; finite differences h1e-6 atol1e-8 rtol1e-5; fixed quadratic optimum .3 from .1, toy lr.01, 250 updates maximum, final action atol2e-5. Saturation tested separately; no physical-validity claim.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification (requirements only; implementation not authorized by this update)

Purpose and scope
- TASK-018 fits Q(critic observations, stored executed action) to fixed terminal episode returns. TASK-019 uses that critic to improve a trainable base actor, with loss -mean(Q(critic_obs, clip(actor(actor_obs), bounds))). Actor updates use newly proposed current-actor actions, not stored actions; stored returns are not actor targets.
- Review the TASK-018 handoff, docs/critic.md, src/channel_sgs/critic.py, src/channel_sgs/actor_pretraining.py, src/channel_sgs/contracts.py and replay contracts before implementation. Keep optional CPU PyTorch and the dependency-free base-package boundary.
- No differentiation through CFD, target networks, bootstrap targets, return rescaling or automatic volume weights. Critic action derivatives are surrogate predictions, not established causal cell sensitivities or evidence of physical improvement.

Actor ownership, optimizer and precision
- Receive an existing trainable base actor, for example one loaded from a previously pretrained actor artifact. Artifact loading is separate; do not train a frozen parameter-noise behavior copy or reinitialize the supplied actor.
- Create an independent fresh actor Adam optimizer: configurable positive finite learning rate, starting 1e-4; betas [0.9,0.999], epsilon 1e-8, weight decay 0, no gradient clipping or learning-rate schedule. Starting settings are not validated SGS policy-learning tuning. Actor-only pretrained artifacts contain no optimizer state to restore.
- Use CPU float64 actor/critic computation and actor optimizer state, including scalar step counters. Exactly widen owned/detached recorded float32 observations; do not recompute features. Honor configurable architectures/activations and independently resolved actor/critic observation contracts. Reject shared actor/critic parameters.
- One caller-supplied batch means exactly one actor optimizer step. No internal sampling, minibatch splitting, repeated fitting, warmup or scheduling. TASK-020 owns batch-size defaults, update counts/order/ratios, replay warmup and combined-loop qualification.

Batch and gradient boundaries
- Accept the existing replay batch but read/validate only actor_observations and critic_observations. Stored actions and labels are ignored, not read, and not validated by the actor update; explicitly test this with changed and invalid unused values. This exemption does not alter critic training, which still validates and uses actions/labels.
- Validate nonempty aligned observation shapes, expected widths/types/precision, finite values, applicable eta ranges and compatible resolved contracts. Detach recorded observations so no upstream/solver graph receives gradients. Supplied batches remain unchanged.
- Clip actor outputs using configured float64 learner bounds, distinct from rounded deployment bounds. Derivative is 1 strictly inside and 0 exactly at and outside both bounds. Implement/test this explicitly rather than assuming library endpoint behavior.
- Retain zero clipping gradients for now: saturated raw outputs receive no direct corrective gradient from that row, even if Q favors moving inward. Do not silently add a straight-through gradient, penalty, squashing function or alternative escape mechanism. Adam history/shared parameters can still move outputs; zero direct gradient is not a blanket promise of no parameter movement.
- Hold critic parameters fixed while preserving differentiation through Q into actions and actor parameters. Preserve critic weights, optimizer state, existing gradients and original parameter flags; restore any temporarily changed flags on success and failure.

Failure behavior
- Input-validation errors raise and stop that update before training-state mutation: actor/critic weights, optimizer state, successful-update count and input batch remain unchanged. The surrounding run should stop unless a caller deliberately catches the error; do not silently skip bad batches. After diagnosis/correction, the same learner may be called again because validation errors do not latch failure.
- Once computation begins, failures (including nonfinite predictions/loss/gradients/parameters/optimizer state) latch a failed learner that refuses further updates. Stop for review and reconstruct from known-good state. No automatic rollback or recovery is claimed; a post-step failure may already have modified actor weights/moments. Failed calls do not increment the successful-update count. Match TASK-018's distinction between retryable validation failures and latched computation failures.

Agreed bounded verification
- Exact loss/gradient fixture: simple actor plus independently specified analytic critic; check negative equal-row mean Q and every actor parameter gradient against hand calculations. Check the first Adam step and exactly one successful step/count per call.
- Compare actor gradients with finite differences away from clipping endpoints and activation corners. Cover strictly interior actions, both exact endpoints and out-of-range actions, including inward-favoring critic gradients with zero clipping derivative.
- Critic isolation: populate critic optimizer state before actor updates, then establish unchanged critic weights, optimizer state, existing gradients and parameter flags. Exercise restoration after injected failures.
- Ignored fields: hold observations fixed and change stored actions/labels, including values invalid for critic training, to establish identical actor updates and no validation/access of those unused entries.
- Exercise every supported actor/critic observation pairing, configurable network shapes and both relu/tanh activations. Verify each model uses its own observation array. Check input immutability, detached recorded inputs, unrelated RNG preservation and rejection of shared parameters.
- Validate empty/misaligned observations, wrong widths/types/precision, invalid eta, nonfinite observations, incompatible contracts and nonfinite computation; verify unchanged-state and stopping rules.
- Known-optimum test uses a fixed independently specified critic Q(critic_obs,a)=observation-dependent offset-(a-a_star)^2, with a_star strictly within the configured SGS bounds. From an interior starting action, a bounded explicit loop must move toward a_star, improve predicted return and reach a recorded tolerance without changing the critic. Exercise supported observation pairings; separately demonstrate saturated zero-gradient behavior. Do not fit a critic inside this test: combined training belongs to TASK-020.
- Before execution, record fixed seeds, exact tolerances, maximum update counts and commands. Agreed CPU test budget: one numerical thread, <=300 seconds per command, <=10 minutes total test time, <=2 GiB memory; no GPU, solver or CFD runs. These limits are not permission for expensive execution.

Settings, handoff and readiness
- Expose useful diagnostics including loss, actor gradient norm and successful update count. Serialize resolved contract, optimizer/precision/clipping/failure rules and other run-affecting settings for successor tasks. Exact module/interface names, diagnostic field names, fixture seeds/tolerances/update ceilings and settings persistence details are routine implementation choices to resolve and record.
- No further scientific or architectural decisions currently block implementation. Document implemented/small-test-verified versus long-run-verified/blocked work explicitly. Toy correctness does not qualify the critic's physical guidance, CFD stability, deployment parity or scientific validity.
- This update records requirements only. Leave To Do and unassigned, with all acceptance criteria/DoD unchecked and no implementation plan or completion claim. No source implementation, tests or GPU/CFD work has been performed for TASK-019. Implementation requires a separate user request.

Implemented optional src/channel_sgs/actor_learning.py and test-first tests/test_actor_learning.py. Baseline 97 passed/9.22s; missing-module red confirmed; first analytic test 1 passed/1.87s; expanded checks 47 passed/4.62s then 113 passed/4.78s. Fixed quadratic optimum .3 from .1 reaches preset atol2e-5 in 250 calls at toy lr.01 across all 10 observation pairings; production starting lr remains1e-4. Tests cover all pairings/both activations, every actor parameter finite difference, explicit clipping endpoints, unused-field access traps, populated critic optimizer/gradient isolation and retryable-versus-latched failures. No GPU/solver/CFD work. Added fresh-pretraining-optimizer isolation and actual admission/replay handoff checks for final regression.
<!-- SECTION:NOTES:END -->
