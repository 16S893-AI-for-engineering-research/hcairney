---
id: TASK-53.1
title: >-
  Separate forcing-pilot setup from coefficient source and support fixed Van
  Driest callbacks
status: Done
assignee:
  - '@pi'
created_date: '2026-10-22 01:16'
updated_date: '2026-10-22 01:31'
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
- [x] #1 Pilot configuration separates explicit case/solver/initialization/work-limit inputs from coefficient-source selection; Van Driest mode requires no learned checkpoint or access to its original training run. Invalid, missing or incompatible physics, mesh, initialization and work-limit inputs fail clearly before sweep work.
- [x] #2 Existing checkpoint-based configurations remain supported with their actor identity, compatibility and historical baseline checks intact. Explicit setup with a learned coefficient source rejects incompatible actor/case inputs rather than silently substituting settings.
- [x] #3 Van Driest mode returns the same exact cell-centre C(y)=0.4*(1-exp(-y_plus/26)) array on every closure callback, with no outer correction and a fixed wall scale derived from case physics. It does not infer coefficients from velocity or chi, train an imitation network, or recompute wall scaling from forced solutions.
- [x] #4 An explicit setup can reuse the physics, mesh, solver controls, initialization and callback limit saved in runs/forcing-pilot-initial without loading its actor checkpoint. Every baseline, ordinary and tighter solve resets independently from the same initializer and retains finite work limits.
- [x] #5 Before forced solves in Van Driest mode, unforced ordinary and tighter baselines must converge; their profile difference is reported without inventing a new numerical agreement threshold or comparing against the historical learned-actor profile. Baseline checks apply even when forced tight_checks is zero; failures retain evidence and stop forced work.
- [x] #6 Existing candidate generation, actual-field saving, seed/count semantics, optional forced tight checks, all-realization acceptance and LES comparison conventions remain intact. Exact saved forcing fields from the original pilot can be reused through a documented, validated input path without redraw or modification; mesh, physics, count and field identity mismatches fail clearly.
- [x] #7 Reports retain chi ranges across callbacks and at the final returned state, coefficient ranges, stress signs, convergence, retries and work, plus existing learned-input and saturation diagnostics where applicable. Fixed-profile reports clearly distinguish diagnostic chi from actor inputs and retain source definitions, input identities and baseline evidence without pretending an actor.pt exists.
- [x] #8 Output must be a new directory; existing pilot results remain untouched. No training input-scaling changes, adaptive preprocessing, forcing tuning, production selection or actual comparison sweep is performed as part of this task.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Automated tests cover strict configuration and setup validation, checkpoint backward compatibility, coefficient-source/setup compatibility, exact fixed Van Driest values and callback invariance, independent resets, callback limits, both baseline outcomes, saved-field reuse/integrity and fixed-profile reporting.
- [x] #2 Documentation and a minimal example show separate setup/coefficient inputs, reuse of the initial pilot setup and saved fields, fixed wall-scale convention, baseline semantics, diagnostics and the command the user can run themselves. Example forcing settings are not presented as selected production settings.
- [x] #3 Relevant tests and configuration-only example checks pass; record commands and limitations. Only bounded automated solver tests needed for verification are permitted: do not launch the actual pilot/comparison sweep or alter runs/forcing-pilot-initial.
- [x] #4 Handoff lists changed files, verification results and how the user can launch a new sweep; explicitly states that training scaling and TASK-53 Stage 2 decisions remain unchanged.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve legacy checkpoint loading; add explicit case/solver-record/initializer/callback-limit setup and a separate learned or fixed Van Driest source, validating all inputs before work.
2. Add state-independent cell-centre Van Driest coefficients and source-aware diagnostics, with ordinary/tighter unforced baseline gates and independent bounded solves.
3. Add pinned saved-field reuse with strict mesh/physics/seed/count/integrity checks before work; retain existing generation and ensemble semantics.
4. Add focused tests and configuration-only examples using the initial pilot records; update documentation and verify without launching a pilot sweep.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented independent setup tables (canonical case or saved problem, solver record settings, validated initializer and explicit callback cap) and separate learned/van_driest source tables, preserving legacy checkpoint configurations. Explicit learned setup must match case/mesh identities, settings, initializer and cap; existing actor ownership and historical reload gate remain intact. Fixed coefficients use actual cell midpoints and fixed sqrt(G*h), with stable -expm1 and no outer correction or actor dependency. No native/scripted-policy changes were needed.
Saved candidates require a pinned metadata SHA-256 and complete TASK-51 artifact validation, exact physics/grid/faces and matching seed/maximum count; all saved artifacts preflight before output creation or solves. Ordinary/tighter fixed unforced baselines both gate forced work, including tight_checks=0, with differences reported but no new agreement threshold. Source-aware coefficient and chi diagnostics preserve learned diagnostics and never create actor.pt in fixed mode.
Verification: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_forcing_pilot.py tests/python/test_forcing_pilot_sources.py tests/python/test_forcing.py tests/python/test_forced_solver.py tests/python/test_selection.py tests/python/test_state_features.py -q --require-retained-inputs => 197 passed, one existing PyTorch CUDA-driver warning (CPU tests). git diff --check passed. New native verification comprises only two bounded four-cell solves; sweep orchestration tests simulate responses.
Configuration-only verification loaded configs/forcing-pilot-van-driest-reuse.toml, independently prepared its 64-cell setup with callback cap 100000 and validated all four exact eight-field initial-pilot artifacts. Both legacy example configurations also resolved and loaded their actor/setup with no solves. Actual comparison sweep NOT launched; runs/forcing-pilot-initial remains untouched. No training scaling, forcing tuning, production selection or TASK-53 Stage 2 decisions changed.
Changed files: python/channel_rans/forcing_pilot.py; tests/python/test_forcing_pilot_sources.py; docs/forcing-pilot.md; configs/forcing-pilot-van-driest-reuse.toml. Documentation includes separate-input examples, fixed wall-scale and baseline conventions, saved-field identity rules, limits and verification evidence.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented TASK-53.1: explicit solve setup independent of learned/fixed Van Driest source, exact invariant callbacks, source-aware diagnostics, two-baseline fixed-mode gate, and pinned exact saved-field reuse. Changed forcing_pilot.py, added test_forcing_pilot_sources.py and configs/forcing-pilot-van-driest-reuse.toml, and updated docs/forcing-pilot.md. Verified 197 focused tests, all four original forcing artifacts and both legacy examples via configuration-only loading, plus git diff --check. Only bounded automated native tests were run; no actual comparison sweep and no modification of the initial pilot. User launch (channel-rans-dev environment): OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 python scripts/sweep_forcing.py configs/forcing-pilot-van-driest-reuse.toml --output runs/forcing-pilot-van-driest-01 (must be new). Training scaling and TASK-53 Stage 2 decisions remain unchanged.
<!-- SECTION:FINAL_SUMMARY:END -->
