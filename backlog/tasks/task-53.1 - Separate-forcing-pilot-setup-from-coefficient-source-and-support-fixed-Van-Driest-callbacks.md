---
id: TASK-53.1
title: >-
  Separate forcing-pilot setup from coefficient source and support fixed Van
  Driest callbacks
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-22 01:16'
updated_date: '2026-10-22 01:22'
labels: []
dependencies: []
references:
  - python/channel_rans/forcing_pilot.py
  - python/channel_rans/scripted.py
  - src/CoefficientField.cpp
  - tests/python/test_forcing_pilot.py
  - docs/forcing-pilot.md
  - runs/forcing-pilot-initial/
parent_task_id: TASK-53
type: feature
ordinal: 88000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user-run pilot in runs/forcing-pilot-initial accepted no complete candidate ensemble, although some individual solves converged. Large chi excursions and exhausted callback budgets make it useful to separate forcing/solver behaviour from a learned actor responding outside its familiar input range. The current pilot obtains case, solver and initialization inputs through a selected actor checkpoint. The agreed feature separates those inputs from the coefficient source and adds an exact, state-independent Van Driest callback. This is implementation and software verification only: the user will run the actual comparison sweep. TASK-53 Stage 2 selection, forcing tuning, production ensembles and training scaling remain outside this task.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Pilot configuration separates explicit case/solver/initialization/work-limit inputs from coefficient-source selection; Van Driest mode requires no learned checkpoint or access to its original training run. Invalid, missing or incompatible physics, mesh, initialization and work-limit inputs fail clearly before sweep work.
- [ ] #2 Existing checkpoint-based configurations remain supported with their actor identity, compatibility and historical baseline checks intact. Explicit setup with a learned coefficient source rejects incompatible actor/case inputs rather than silently substituting settings.
- [ ] #3 Van Driest mode returns the same exact cell-centre C(y)=0.4*(1-exp(-y_plus/26)) array on every closure callback, with no outer correction and a fixed wall scale derived from case physics. It does not infer coefficients from velocity or chi, train an imitation network, or recompute wall scaling from forced solutions.
- [ ] #4 An explicit setup can reuse the physics, mesh, solver controls, initialization and callback limit saved in runs/forcing-pilot-initial without loading its actor checkpoint. Every baseline, ordinary and tighter solve resets independently from the same initializer and retains finite work limits.
- [ ] #5 Before forced solves in Van Driest mode, unforced ordinary and tighter baselines must converge; their profile difference is reported without inventing a new numerical agreement threshold or comparing against the historical learned-actor profile. Baseline checks apply even when forced tight_checks is zero; failures retain evidence and stop forced work.
- [ ] #6 Existing candidate generation, actual-field saving, seed/count semantics, optional forced tight checks, all-realization acceptance and LES comparison conventions remain intact. Exact saved forcing fields from the original pilot can be reused through a documented, validated input path without redraw or modification; mesh, physics, count and field identity mismatches fail clearly.
- [ ] #7 Reports retain chi ranges across callbacks and at the final returned state, coefficient ranges, stress signs, convergence, retries and work, plus existing learned-input and saturation diagnostics where applicable. Fixed-profile reports clearly distinguish diagnostic chi from actor inputs and retain source definitions, input identities and baseline evidence without pretending an actor.pt exists.
- [ ] #8 Output must be a new directory; existing pilot results remain untouched. No training input-scaling changes, adaptive preprocessing, forcing tuning, production selection or actual comparison sweep is performed as part of this task.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Automated tests cover strict configuration and setup validation, checkpoint backward compatibility, coefficient-source/setup compatibility, exact fixed Van Driest values and callback invariance, independent resets, callback limits, both baseline outcomes, saved-field reuse/integrity and fixed-profile reporting.
- [ ] #2 Documentation and a minimal example show separate setup/coefficient inputs, reuse of the initial pilot setup and saved fields, fixed wall-scale convention, baseline semantics, diagnostics and the command the user can run themselves. Example forcing settings are not presented as selected production settings.
- [ ] #3 Relevant tests and configuration-only example checks pass; record commands and limitations. Only bounded automated solver tests needed for verification are permitted: do not launch the actual pilot/comparison sweep or alter runs/forcing-pilot-initial.
- [ ] #4 Handoff lists changed files, verification results and how the user can launch a new sweep; explicitly states that training scaling and TASK-53 Stage 2 decisions remain unchanged.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve legacy checkpoint loading; add explicit case/solver-record/initializer/callback-limit setup and a separate learned or fixed Van Driest source, validating all inputs before work.
2. Add state-independent cell-centre Van Driest coefficients and source-aware diagnostics, with ordinary/tighter unforced baseline gates and independent bounded solves.
3. Add pinned saved-field reuse with strict mesh/physics/seed/count/integrity checks before work; retain existing generation and ensemble semantics.
4. Add focused tests and configuration-only examples using the initial pilot records; update documentation and verify without launching a pilot sweep.
<!-- SECTION:PLAN:END -->
