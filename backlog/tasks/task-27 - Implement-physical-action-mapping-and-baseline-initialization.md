---
id: TASK-27
title: Implement physical action mapping and baseline initialization
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 22:31'
labels: []
milestone: m-4
dependencies:
  - TASK-26
  - TASK-6
references:
  - implementation_guide.md
ordinal: 27000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Section 6.1; DECISIONS.md D9; TASK-23 action sensitivity.

Purpose: provide the shared conversion from actor output to physical coefficient C and initialize the actor output head to the undamped C=kappa=0.4 baseline. Critic actions, executed solver C and actor differentiation must describe exactly the same quantity.

Approved decisions: provisional C_max=1 and direct physical output C=torch.clamp(C_raw, min=0, max=1), with exact zero and one. Use standard PyTorch backward behavior: the local derivative dC/dC_raw is 1 inside the interval and at both endpoints, and 0 strictly outside. This is the clipping derivative, not the loss gradient; loss gradients follow the chain rule. No scaling, smooth replacement, straight-through estimator, or hidden solver modification. Reject NaN and infinities before clipping; finite out-of-range outputs are clipped normally.

Initialize the scalar final output layer with zero weights and bias 0.4. Accept and document that earlier layers initially receive zero gradients, while the output bias and weights connected to nonzero features can receive gradients immediately.

Reuse the completed TASK-26 action-map configuration/version contract. Raw z and pre-bound C_raw are numerically identical for this direct map; expose both meanings and executed C explicitly.

Scope guard: implement only the reusable map, baseline-head initialization helper and focused tests/documentation. Full networks belong to TASK-31, owned evaluation records to TASK-28, solver evaluation lifecycle and saved velocity initialization to TASK-29, and learning/replay/calibration to later tasks. Gradient-path checks use small artificial-loss fixtures without a working learner or flow solve. Preserve the guide contracts and milestone gate; passing tests is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A reusable action map consumes the TASK-26 versioned action-map contract and uses standard torch.clamp for direct physical C_raw with provisional C_max=1, guaranteeing 0<=C<=1 for finite inputs including exact zero and one. No scaling, smoothing, straight-through gradient or hidden solver-side action modification is introduced.
- [ ] #2 Raw z, pre-bound C_raw and executed physical C are accessible with documented meanings; z and C_raw are identical under the direct map. The differentiable executed C is the value intended for both critic and solver; exposing intermediate values does not break its gradient path.
- [ ] #3 NaN and positive/negative infinity are rejected with clear errors before clipping. Finite values below zero or above one remain valid raw outputs and clip to the corresponding bound.
- [ ] #4 Tests verify clipping values below, at, between and above the bounds, and its local derivative: 1 inside and at 0 and 1, 0 strictly outside. Artificial losses verify chain-rule loss gradients; finite-difference checks are made away from the nondifferentiable endpoints, not used to assert a unique endpoint derivative.
- [ ] #5 A reusable scalar output-head initialization helper sets final-layer weights to zero and bias to kappa=0.4, producing constant raw and executed C=0.4 for varied batched inputs without choosing the full actor architecture or hidden-layer initialization.
- [ ] #6 Small test fixtures demonstrate available gradient paths at baseline initialization: nonzero output-bias gradients, output-weight gradients for suitable nonzero features, and zero earlier-layer gradients with zero head weights. A controlled nonzero-head-weight fixture demonstrates that gradients can subsequently reach earlier layers; no learner, critic fitting or flow solve is required.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests pass for bounds, endpoint backward convention, saturation, nonfinite rejection, exposed values, chain-rule and away-from-kink finite-difference gradients, baseline outputs and initial/subsequent gradient paths.
- [ ] #2 Relevant existing Python tests pass; implementation notes record commands, results and verification limits. Tests follow the existing CPU/dtype contract without changing global PyTorch defaults.
- [ ] #3 Component documentation explains raw/pre-bound/executed values, the clipping derivative versus the loss gradient, endpoint behavior, nonfinite rejection and the initialization gradient trade-off. Include a small artificial-loss example, not a production learning objective.
- [ ] #4 During implementation, reconcile implementation_guide.md Section 6.1 and DECISIONS.md D9 with the approved endpoint convention, nonfinite handling and head initialization; reuse TASK-26 schema identifiers rather than introduce a competing configuration contract.
- [ ] #5 Implementation notes record delivered scope and deferred integration; the plan matches delivery, criteria are checked only against verification evidence, and no physical-model validation, production learner calibration or full-network implementation is claimed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect the delivered TASK-26 action-map schema, current Python packaging/CPU dtype contract and TASK-6 gradient fixtures. Reuse their applicable contracts, but do not copy TASK-6's scaled toy map.
2. Write failing focused tests for direct clipping, intermediate values, nonfinite rejection, endpoint/saturation derivatives, chain-rule losses and finite differences away from the bounds.
3. Implement the minimal reusable action-map component using torch.clamp, preserving the executed-C gradient path and rejecting nonfinite inputs before clipping. Do not wire an evaluation lifecycle or alter solver behavior.
4. Write tests for the baseline head helper and a small multilayer fixture: constant C=0.4 on varied inputs, initial output-layer gradients, initial zero earlier-layer gradients, and restored earlier-layer paths with controlled nonzero head weights. Implement zero-weight/0.4-bias initialization without selecting a production architecture.
5. Document the component and artificial-loss example; reconcile guide Section 6.1 and D9 with the approved decisions. Full-network use and solver lifecycle integration remain later tasks.
6. Run focused and relevant existing Python tests, record commands/results and limits, then verify acceptance criteria and Definition of Done against evidence.

Execution detail: share action-map field validation with Experiment; retain null for incomplete inspection, reject zero as superseded, and require one for the executable map. Use explicit CPU float64 tensors and scalar nn.Linear heads; preserve optional PyTorch imports outside experiment schemas.

Blocker: resolve actual torch.clamp endpoint behavior versus approved derivative before completing remaining fixtures and documentation. Do not add a custom backward or silently change the approved contract.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implementation paused on a verified contract conflict: installed torch 2.14.1+cu130 gives clamp local gradients [0,1,0] at raw [0,0.4,1], not approved [1,1,1]. Reproduced in a fresh Python process with plain torch.clamp(x,min=0,max=1). No workaround or test weakening applied. Partial actions.py and shared schema validation are present; endpoint test remains intentionally failing. User decision required before proceeding: revise endpoint contract to standard installed behavior or authorize a compatible PyTorch version. No criteria checked and no completion claimed. Commands use /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python. Initial regression: 114 passed, 54 failed due to stale extension lacking Solver; rebuilt editable Release extension with pip install --no-deps --no-build-isolation -e . --config-settings=cmake.build-type=Release. Focused action/schema run: 74 passed, 1 endpoint failure. Documentation reconciliation and remaining focused fixtures deferred pending decision.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
created: 2026-10-10 22:13
---
User approved standard PyTorch clipping, zero final-layer weights with bias 0.4, and rejection of nonfinite outputs. Discussion clarified that a clipping derivative of 1 passes the loss gradient unchanged; it does not set the loss gradient to 1. Gradient-path tests need only small artificial-loss fixtures, not a working learner. This update records decisions and planning only: no source edits or implementation requested, and task remains To Do.
---
<!-- COMMENTS:END -->
