---
id: TASK-6
title: Verify terminal-loss and physical-action gradients on a toy problem
status: Done
assignee:
  - '@1hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-06 23:01'
labels:
  - decision-needed
milestone: m-0
dependencies:
  - TASK-4
references:
  - implementation_guide.md
modified_files:
  - DECISIONS.md
  - docs/task-6-terminal-learner-spike.md
  - tests/python/terminal_learner_spike.py
  - tests/python/test_terminal_learner_spike.py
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
- [x] #1 Exact analytic fixtures verify terminal MSE values and critic-parameter gradients, actor-loss sign, and action-gradient directions on both sides of the quadratic optimum, independently of learned-critic approximation error.
- [x] #2 Central finite differences validate critic action derivatives and actor-parameter gradients through the bounded physical action map at multiple interior points. Endpoint outputs and zero actor gradients strictly outside the clipping interval are tested; finite differences do not straddle or claim differentiability at the kinks, and no straight-through estimator is used.
- [x] #3 Terminal targets exactly equal detached stored returns, with no bootstrap or target networks. Tests using deliberately graph-connected inputs verify that critic regression cannot backpropagate into the stored return/action producers. During actor differentiation, critic parameter gradients are disabled and critic weights remain unchanged, while nonzero interior action/actor gradients remain available; gradient flags are restored afterward.
- [x] #4 A reproducible CPU float64 demonstration fits a small critic to a fixed action/return table, then optimizes a small actor through that frozen learned critic using separate Adam optimizers. From interior starts on both sides of the optimum, true analytic return improves and final action error meets a documented test-only tolerance within a fixed budget. Critic fit and action-gradient quality are checked at independent probe actions; the actor update does not use the analytic reward gradient directly.
- [x] #5 The harness remains private and independent of solver calls, online collection, exploration, replay and production lifecycle machinery. Toy models, bounds and numerical settings are explicitly identified as fixtures rather than production defaults.
- [x] #6 An additional reproducible contextual experiment uses s in [-1,1], C_star(s)=0.5+0.25*s and R(s,C)=-(C-C_star(s))^2. A critic fitted to fixed (s,C,R) records guides an observation-dependent actor through the bounded map with s held fixed. Held-out observations are excluded from both critic fitting and actor optimization; critic value/action-gradient checks and actor finite differences pass, true return improves from initialization, and maximum action error meets a documented tolerance that rules out a constant policy. The learned policy outperforms the best constant-action baseline on the declared held-out set. Actor optimization uses neither optimal-action labels nor direct analytic reward gradients; no state transitions or flow-feedback differentiation are introduced.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests cover every acceptance criterion; record commands and outcomes, including the existing Python regression suite, before checking any criterion.
- [x] #2 Document the toy objective/map, model definitions, fixed dataset and probe points, initializations/seeds, optimizer settings, iteration budgets, finite-difference steps and justified tolerances. Record critic error, gradient agreement and final action/return results for the learning demonstration.
- [x] #3 Document a reproducible invocation and explicitly state the toy-versus-production boundary and scientific limitations. Update DECISIONS.md with TASK-6 feasibility evidence while leaving physical D9 and production D15 choices unresolved.
- [x] #4 Review the final changes for no public production learner API, no new runtime dependency or global dtype mutation, and no accidental solver/replay/exploration integration; keep the implementation plan aligned with the delivered harness.
- [x] #5 Document both scalar and contextual experiments, including observation roles, fixed training grids, held-out observations/action probes, analytic and learned gradient checks, action-function error and constant-policy comparison. State explicitly that contextual success tests observation-conditioned terminal learning, not policy-dependent equilibrium-state feedback.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add private pytest-only float64 fixtures for the bounded action map, scalar/contextual terminal objectives, loss detachment, and temporary critic freezing.
2. Add independent analytic/autograd and central-finite-difference tests, including clipping endpoints/saturation and optimizer/gradient isolation.
3. Add deterministic fixed-data scalar and contextual learned-critic demonstrations, calibrate predeclared test settings, and assert independent value/action-gradient and held-out policy outcomes.
4. Document all toy fixtures, settings, measured evidence, reproduction commands, and scientific/scope limitations; update D9/D15 evidence without resolving production choices.
5. Run focused tests repeatedly and the available full Python regression suite, review scope, then finalize TASK-6 against each criterion.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented a pytest-private TASK-6 harness with explicit CPU float64 tensors, analytic loss/gradient fixtures, central finite differences, detached fixed-record regression, temporary critic freezing, and separate Adam optimizers. Added deterministic scalar and contextual fixed-data demonstrations and documented all grids, probes, budgets, tolerances, measured results, and scope limits. Updated D9/D15 with toy-only feasibility evidence while preserving unresolved production decisions.

Verification: focused suite passed twice consecutively (8 passed each); full existing Python suite passed (32 passed). The installed CUDA-enabled PyTorch emitted one non-failing warning that the host NVIDIA driver is older than that build; all tensors and work remained explicitly on CPU. The initial full-suite baseline was blocked by a stale editable extension lacking the already-existing TASK-5 symbol; rebuilding the editable Release extension resolved that environment issue before the final regression run.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the private TASK-6 CPU-float64 terminal-learning feasibility harness. Exact fixtures verify MSE, detachment, loss signs, clipping/saturation, finite-difference action and actor gradients, critic freezing, and optimizer isolation. Deterministic scalar and contextual fixed-record critics guide bounded actors to independent/held-out analytic optima without reward gradients or labels; measured errors and all test-only settings are documented in docs/task-6-terminal-learner-spike.md. DECISIONS.md now records this as toy-only D9/D15 evidence while leaving production mapping and learner settings unresolved. Verification passed twice for the focused suite (8 tests each), passed the full Python regression suite (32 tests), passed py_compile and git diff --check, and confirmed the harness has no channel_rans/solver/replay/exploration integration.
<!-- SECTION:FINAL_SUMMARY:END -->
