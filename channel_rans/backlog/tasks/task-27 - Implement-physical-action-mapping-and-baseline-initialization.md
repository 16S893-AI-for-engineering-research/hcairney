---
id: TASK-27
title: Implement physical action mapping and baseline initialization
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 22:36'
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

Approved decisions: provisional C_max=1 and direct physical output C=torch.clamp(C_raw, min=0, max=1), with exact zero and one. Use standard PyTorch backward behavior: the local derivative dC/dC_raw is 1 strictly inside the interval, and 0 at both endpoints and strictly outside in the tested PyTorch 2.14.1 environment. This is the clipping derivative, not the loss gradient; loss gradients follow the chain rule. No scaling, smooth replacement, straight-through estimator, or hidden solver modification. Reject NaN and infinities before clipping; finite out-of-range outputs are clipped normally.

Initialize the scalar final output layer with zero weights and bias 0.4. Accept and document that earlier layers initially receive zero gradients, while the output bias and weights connected to nonzero features can receive gradients immediately.

Reuse the completed TASK-26 action-map configuration/version contract. Raw z and pre-bound C_raw are numerically identical for this direct map; expose both meanings and executed C explicitly.

Scope guard: implement only the reusable map, baseline-head initialization helper and focused tests/documentation. Full networks belong to TASK-31, owned evaluation records to TASK-28, solver evaluation lifecycle and saved velocity initialization to TASK-29, and learning/replay/calibration to later tasks. Gradient-path checks use small artificial-loss fixtures without a working learner or flow solve. Preserve the guide contracts and milestone gate; passing tests is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A reusable action map consumes the TASK-26 versioned action-map contract and uses standard torch.clamp for direct physical C_raw with provisional C_max=1, guaranteeing 0<=C<=1 for finite inputs including exact zero and one. No scaling, smoothing, straight-through gradient or hidden solver-side action modification is introduced.
- [x] #2 Raw z, pre-bound C_raw and executed physical C are accessible with documented meanings; z and C_raw are identical under the direct map. The differentiable executed C is the value intended for both critic and solver; exposing intermediate values does not break its gradient path.
- [x] #3 NaN and positive/negative infinity are rejected with clear errors before clipping. Finite values below zero or above one remain valid raw outputs and clip to the corresponding bound.
- [x] #4 A reusable scalar output-head initialization helper sets final-layer weights to zero and bias to kappa=0.4, producing constant raw and executed C=0.4 for varied batched inputs without choosing the full actor architecture or hidden-layer initialization.
- [x] #5 Small test fixtures demonstrate available gradient paths at baseline initialization: nonzero output-bias gradients, output-weight gradients for suitable nonzero features, and zero earlier-layer gradients with zero head weights. A controlled nonzero-head-weight fixture demonstrates that gradients can subsequently reach earlier layers; no learner, critic fitting or flow solve is required.
- [x] #6 Tests verify clipping values below, at, between and above the bounds and the approved installed PyTorch 2.14.1 local derivative: 1 strictly inside, 0 at 0 and 1 and strictly outside. Artificial losses verify chain-rule loss gradients; finite differences are checked away from the nondifferentiable endpoints, not used to assert a unique endpoint derivative.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests pass for bounds, endpoint backward convention, saturation, nonfinite rejection, exposed values, chain-rule and away-from-kink finite-difference gradients, baseline outputs and initial/subsequent gradient paths.
- [x] #2 Relevant existing Python tests pass; implementation notes record commands, results and verification limits. Tests follow the existing CPU/dtype contract without changing global PyTorch defaults.
- [x] #3 Component documentation explains raw/pre-bound/executed values, the clipping derivative versus the loss gradient, endpoint behavior, nonfinite rejection and the initialization gradient trade-off. Include a small artificial-loss example, not a production learning objective.
- [x] #4 During implementation, reconcile implementation_guide.md Section 6.1 and DECISIONS.md D9 with the approved endpoint convention, nonfinite handling and head initialization; reuse TASK-26 schema identifiers rather than introduce a competing configuration contract.
- [x] #5 Implementation notes record delivered scope and deferred integration; the plan matches delivery, criteria are checked only against verification evidence, and no physical-model validation, production learner calibration or full-network implementation is claimed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse the shared TASK-26 v1 action-map validation; require kink_gradient=zero for execution and keep null inspection-only. Use unchanged torch.clamp with the user-approved installed endpoint behavior.
2. Complete focused bounds, intermediate-value, nonfinite, CPU/dtype, chain-rule and away-from-kink finite-difference tests.
3. Verify scalar-head baseline outputs and initial/subsequent gradient paths using small artificial-loss fixtures.
4. Reconcile component documentation, guide Section 6.1, D9, schema documentation and example with zero endpoint derivatives.
5. Run focused and existing Python tests, record evidence and limits, and finalize TASK-27 only against verified criteria.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implementation paused on a verified contract conflict: installed torch 2.14.1+cu130 gives clamp local gradients [0,1,0] at raw [0,0.4,1], not approved [1,1,1]. Reproduced in a fresh Python process with plain torch.clamp(x,min=0,max=1). No workaround or test weakening applied. Partial actions.py and shared schema validation are present; endpoint test remains intentionally failing. User decision required before proceeding: revise endpoint contract to standard installed behavior or authorize a compatible PyTorch version. No criteria checked and no completion claimed. Commands use /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python. Initial regression: 114 passed, 54 failed due to stale extension lacking Solver; rebuilt editable Release extension with pip install --no-deps --no-build-isolation -e . --config-settings=cmake.build-type=Release. Focused action/schema run: 74 passed, 1 endpoint failure. Documentation reconciliation and remaining focused fixtures deferred pending decision.

Resolved blocker: user approved unmodified installed torch.clamp behavior, with local derivative 1 strictly inside and 0 at endpoints/outside. Updated task description/criteria, shared schema validation, example kink_gradient=zero, README, guide 6.1, D9 and schema/component documentation; supersedes the earlier endpoint-one assumption. No custom backward or solver modification.
Delivered actions.py PhysicalActionMap/PhysicalAction and scalar initialize_head helper. Returned graph tensors are explicitly not owned records. CPU float64 is enforced without default changes; null endpoint choice remains inspection-only, one is rejected. Focused tests verify aliases, values, bounds, endpoint/saturation derivatives, all nonfinite cases, artificial-loss chain rule, away-from-kink finite differences, shape/input preservation, configuration ownership, baseline outputs, head-only mutation, initial blocked hidden gradients and subsequent nonzero hidden gradients.
Verification interpreter: /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python (torch 2.14.1+cu130). python -m pytest tests/python/test_actions.py tests/python/test_experiment.py -q: 113 passed. TASK25_RUN_SOLVER="$PWD/build/python/cp311-cp311-linux_x86_64/Release/run_solver" python -m pytest tests/python -q: 208 passed. Initial post-rebuild full-suite run lacked TASK25_RUN_SOLVER (six parity setup failures); rerun with matched runner passed. One old-CUDA-driver warning from PyTorch; all action/gradient fixtures use CPU. Executed component documentation code block and independently asserted C=0.4, bias gradient=6 and weight gradient=[[12,18]]; passed. Experiment --dry-run succeeds and remains incomplete without solving. git diff --check passes.
Evidence covers all six current acceptance criteria and five DoD items. Endpoint-one criterion was explicitly revised after user approval, not bypassed. Documentation reviewed for raw/pre-bound/executed meanings, loss-vs-map derivatives, version caveat, nonfinite handling and initialization trade-off. Deferred: full networks TASK-31, owned records TASK-28, evaluation lifecycle/saved velocity initialization TASK-29 and later learning/calibration. No new physical study, model validation, bound representability guarantee, GPU qualification or production learner calibration is claimed.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
created: 2026-10-10 22:13
---
User approved standard PyTorch clipping, zero final-layer weights with bias 0.4, and rejection of nonfinite outputs. Discussion clarified that a clipping derivative of 1 passes the loss gradient unchanged; it does not set the loss gradient to 1. Gradient-path tests need only small artificial-loss fixtures, not a working learner. This update records decisions and planning only: no source edits or implementation requested, and task remains To Do.
---

author: @pi
created: 2026-10-10 22:34
---
User approved installed PyTorch behavior: local derivative 0 at both endpoints, 1 strictly inside, 0 strictly outside. This supersedes the earlier endpoint-one decision and resolves the blocker; standard torch.clamp remains unchanged.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented reusable direct physical action mapping and scalar baseline-head initialization with CPU float64 contracts. Uses unchanged torch.clamp and user-approved PyTorch 2.14.1 zero endpoint gradients; relevant configuration, decisions and documentation are reconciled. Verified 113 focused/schema tests, all 208 Python tests with matched Release runner, executed documentation example, dry-run and diff checks. Full networks, records, solver lifecycle and learning remain deferred; software evidence only, not physical-model validation.
<!-- SECTION:FINAL_SUMMARY:END -->
