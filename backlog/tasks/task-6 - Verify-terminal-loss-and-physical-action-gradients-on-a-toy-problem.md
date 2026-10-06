---
id: TASK-6
title: Verify terminal-loss and physical-action gradients on a toy problem
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
updated_date: '2026-10-06 22:49'
labels:
  - decision-needed
milestone: m-0
dependencies:
  - TASK-4
references:
  - implementation_guide.md
ordinal: 6000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.1–6.3; Section 7 early feasibility gate; DECISIONS.md D9, D15 and D19.

Purpose: verify minimal terminal actor–critic loss semantics and gradient plumbing on a controlled analytic toy before production learner integration. This is a private feasibility/test harness, not the full training system or a public learner API.

Agreed toy scope:
- Use a scalar quadratic terminal return R(C)=-(C-C_star)^2 with an interior optimum; use test-only C_max=1 and C_star=0.6.
- Exercise the proposed map C=C_max*clip((z+1)/2,0,1), including endpoint values and saturation, with CPU torch.float64.
- Separate exact analytic loss/gradient checks from a small trainable-critic demonstration. Generate a fixed table of actions and detached returns covering the toy action range, fit the critic, then freeze its parameters and optimize a small actor through the learned critic and bounded map toward the known optimum.
- Use small test-only models and separate Adam optimizers. Stored behavior actions/returns are fixed data; actor updates retain gradients through current mapped actions. No bootstrap, target networks, hidden regularization or straight-through gradients.

Explicitly out of scope: RANS solves, physical targets, online data collection, behavior-policy snapshots/parameter-noise exploration, replay buffers/group sampling, evaluation commit/failure lifecycle, alternating online training, production configuration/serialization/version counters, checkpointing and model selection. TASK-27 owns production action mapping; TASK-31 owns production models; TASK-34 owns production learner updates; subsequent tasks own calibration and integration.

Decision boundary: the user approved this toy-only approach. Architecture, initialization, seeds, Adam rates, fixed dataset size, iteration budgets and numerical tolerances must be documented as test settings during implementation. These do not resolve production D15 settings, select the physical-study C_max, or settle the production hard-versus-smooth map decision under D9. TASK-4 is complete; there is no outstanding prerequisite. The implementation plan remains subject to user review before source changes.

Scope guard: passing tests establishes software/toy feasibility only. It does not establish neural-critic reliability on flow data, useful physical learning, or physical-model validation.

Additional agreed experiment — observation-dependent terminal objective:
Retain the constant-optimum analytic checks and scalar learning baseline above, and add a contextual experiment with s in [-1,1], C_star(s)=0.5+0.25*s, and R(s,C)=-(C-C_star(s))^2. The optimum ranges from 0.25 to 0.75 within the same test-only [0,1] action bounds. Fit Q_phi(s,C) on a fixed table of observation/action/detached-return triples, then optimize C=pi_theta(s) through the frozen learned critic. This checks use of observations rather than only learning one constant action.

The observation is an exogenous, fixed input: during actor differentiation hold s fixed and differentiate Q through C into actor parameters. No derivative through observation generation, state transition, solver or reconverged flow is involved. Evaluate the learned action function at observations withheld from both critic fitting and actor optimization. This remains a one-step contextual terminal problem, not a sequential environment or a test of policy-dependent equilibrium-state feedback.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Exact analytic fixtures verify terminal MSE values and critic-parameter gradients, actor-loss sign, and action-gradient directions on both sides of the quadratic optimum, independently of learned-critic approximation error.
- [ ] #2 Central finite differences validate critic action derivatives and actor-parameter gradients through the bounded physical action map at multiple interior points. Endpoint outputs and zero actor gradients strictly outside the clipping interval are tested; finite differences do not straddle or claim differentiability at the kinks, and no straight-through estimator is used.
- [ ] #3 Terminal targets exactly equal detached stored returns, with no bootstrap or target networks. Tests using deliberately graph-connected inputs verify that critic regression cannot backpropagate into the stored return/action producers. During actor differentiation, critic parameter gradients are disabled and critic weights remain unchanged, while nonzero interior action/actor gradients remain available; gradient flags are restored afterward.
- [ ] #4 A reproducible CPU float64 demonstration fits a small critic to a fixed action/return table, then optimizes a small actor through that frozen learned critic using separate Adam optimizers. From interior starts on both sides of the optimum, true analytic return improves and final action error meets a documented test-only tolerance within a fixed budget. Critic fit and action-gradient quality are checked at independent probe actions; the actor update does not use the analytic reward gradient directly.
- [ ] #5 The harness remains private and independent of solver calls, online collection, exploration, replay and production lifecycle machinery. Toy models, bounds and numerical settings are explicitly identified as fixtures rather than production defaults.
- [ ] #6 An additional reproducible contextual experiment uses s in [-1,1], C_star(s)=0.5+0.25*s and R(s,C)=-(C-C_star(s))^2. A critic fitted to fixed (s,C,R) records guides an observation-dependent actor through the bounded map with s held fixed. Held-out observations are excluded from both critic fitting and actor optimization; critic value/action-gradient checks and actor finite differences pass, true return improves from initialization, and maximum action error meets a documented tolerance that rules out a constant policy. The learned policy outperforms the best constant-action baseline on the declared held-out set. Actor optimization uses neither optimal-action labels nor direct analytic reward gradients; no state transitions or flow-feedback differentiation are introduced.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests cover every acceptance criterion; record commands and outcomes, including the existing Python regression suite, before checking any criterion.
- [ ] #2 Document the toy objective/map, model definitions, fixed dataset and probe points, initializations/seeds, optimizer settings, iteration budgets, finite-difference steps and justified tolerances. Record critic error, gradient agreement and final action/return results for the learning demonstration.
- [ ] #3 Document a reproducible invocation and explicitly state the toy-versus-production boundary and scientific limitations. Update DECISIONS.md with TASK-6 feasibility evidence while leaving physical D9 and production D15 choices unresolved.
- [ ] #4 Review the final changes for no public production learner API, no new runtime dependency or global dtype mutation, and no accidental solver/replay/exploration integration; keep the implementation plan aligned with the delivered harness.
- [ ] #5 Document both scalar and contextual experiments, including observation roles, fixed training grids, held-out observations/action probes, analytic and learned gradient checks, action-function error and constant-policy comparison. State explicitly that contextual success tests observation-conditioned terminal learning, not policy-dependent equilibrium-state feedback.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
PROPOSED — awaiting user review; no implementation authorized by this planning update.

1. Establish private fixtures and reproducibility settings.
   - Follow the existing pytest layout under tests/python and the CPU float64 contract in pyproject.toml and DECISIONS.md. Proposed home: tests/python/test_terminal_learner_spike.py, with private test helpers only if needed; no production learner API or C++ changes.
   - Use C_max=1, C_star=0.6, fixed actions spanning [0,1], and independent interior probe actions. Isolate any seeded RNG use and specify dtype/device explicitly.
   - Start with an affine scalar actor on a constant observation and a tiny smooth feed-forward critic (proposed one 16-unit tanh hidden layer). These are test-only choices, not the later two-layer production proposal. Use exact analytic functions separately as gradient oracles.

2. Test-first analytic terminal semantics.
   - Add failing tests for hand-computed MSE and critic derivatives, negative-Q actor loss, and correct action-gradient signs on either side of C_star; implement only the minimal private helpers needed to pass them.
   - Test graph-connected stored returns/actions to demonstrate detachment, exact target equality, and no gradients into their producers. Check that critic and actor optimizer steps mutate only their intended parameters.

3. Test-first mapped gradients and critic freezing.
   - Test map endpoints and saturated outputs/zero derivatives. Compare autograd with central finite differences for action derivatives and actor parameters at several nonsaturated points, keeping perturbations away from kinks.
   - Begin finite-difference calibration near step 1e-6 in float64 and check neighboring step sizes; record justified absolute/relative tolerances rather than weakening assertions to hide disagreement.
   - Verify that freezing the critic preserves the action path, produces no new critic parameter gradients, leaves critic weights unchanged during actor optimization, and restores the original gradient flags. Clear stale gradients before isolation assertions.

4. Add the controlled learned-critic demonstration.
   - Generate the fixed action/return table once. Fit the small critic with full-batch terminal MSE and Adam under a fixed budget; verify finite losses/gradients and value/action-gradient accuracy on independent probes.
   - Freeze that fitted critic and optimize separately initialized actors from C=0.2 and C=0.8 using their own Adam optimizer state and the negative learned-Q loss. No analytic reward derivative enters actor optimization and no new training records are collected.
   - Require improvement in true analytic return and proximity to C_star for both starts. Record initialization/seed, rates, budgets, gradient-quality thresholds and final-action tolerance as explicit reproducible test settings. Keep analytic correctness tests separate so approximation/optimization failures are diagnosable.

5. Add the observation-dependent experiment alongside the scalar baseline.
   - Add test-first analytic fixtures for C_star(s)=0.5+0.25*s and R(s,C)=-(C-C_star(s))^2 on s in [-1,1]. Verify action-gradient signs at several fixed observations and finite-difference actor-parameter gradients with observations held fixed.
   - Use an affine actor head z(s)=w*s+b followed by the same bounded map, and a separate tiny smooth critic taking both s and physical C. The analytic optimum is representable by this actor; do not initialize it with the known optimal slope or train it against action labels.
   - Build a fixed training grid of (s,C,R) triples covering the observation/action ranges. Predeclare disjoint held-out observation points and independent action probes; exclude held-out observations from critic fitting and actor optimization. Use deterministic fixtures and document settings separately from the scalar baseline.
   - Fit the contextual critic with terminal MSE, check its values and action derivatives against the analytic objective on held-out probes, then freeze it. Optimize the actor using only the negative learned-Q loss at fixed training observations. Retain detachment, critic-freezing and optimizer-isolation checks.
   - Evaluate true analytic return and action error on held-out observations, including negative and positive s. Require improvement from initialization and a documented maximum action-error tolerance tight enough to reject a constant policy. Report the learned action variation and comparison against the best constant-action baseline for the declared held-out set. Analytic optima/returns are diagnostics, not actor training labels or direct reward-gradient updates.
   - Keep this a fixed-data one-step contextual experiment: no state dynamics, online collection or flow-feedback claim.

6. Verify, document and hand off evidence.
   - Run the focused tests repeatedly for reproducibility, then the existing Python regression suite in the documented environment. Record actual commands, results and measured errors; do not infer physical validity from success.
   - Add a short evidence/reproduction note (proposed docs/task-6-terminal-learner-spike.md) and update DECISIONS.md only with toy feasibility findings, preserving unresolved physical action-map/bound and production learner settings.
   - Review scope and settings, update task notes with evidence, and only then evaluate acceptance criteria and Definition of Done. Production reuse/integration remains for TASK-27, TASK-31 and TASK-34 onward.
<!-- SECTION:PLAN:END -->
