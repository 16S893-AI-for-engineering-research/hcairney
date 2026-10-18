---
id: TASK-78
title: Assess three-cell state-input stencils for Van Driest actor pretraining
status: To Do
assignee: []
created_date: '2026-10-18 17:41'
labels: []
dependencies:
  - TASK-77
references:
  - TASK-76
  - python/channel_rans/state_pretrain.py
documentation:
  - docs/task-76-results.md
ordinal: 77000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-76 scalar fits failed coefficient qualification, with nearby scalar inputs at near-wall and centreline locations requiring different targets. This suggests that neighbouring state information may help, without proving a fundamental scalar-input limitation. The user agreed to a minimal ordered three-cell-centre input [x_(i-1), x_i, x_(i+1)], where x is the existing scaled log1p(abs(U_y)*y^2/nu) feature. Repeat the centre value for a missing endpoint neighbour: [x_0,x_0,x_1] and [x_(N-2),x_(N-1),x_(N-1)]. Keep the fixed TASK-75 N64 scale for every component and mesh. No coordinates, spacing inputs, additional gradients or larger stencil are proposed. Compare against TASK-76 using the retained own-state N256 training, N64 selection and N128 assessment datasets; N128 has already been inspected and is a cross-mesh comparison, not a fresh unseen confirmation. Recommended controlled protocol: same [16,16] hidden layers, tanh/ReLU, shared seeds 7600111/7600121/7600131, optimizer, regional loss, gates and stopping rules; six fits with at most 300000 total updates. Neighbour spacing varies with mesh, and endpoint repetition reveals boundary proximity; both limit interpretation. Begin only after the scalar-flow results from TASK-77 have been reviewed with the user. Authorization is task creation only; separate implementation and launch approvals are required. Coupled stencil-network flow solves, new reference meshes, RL training and outcome-driven tuning sweeps require a separate decision.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The ordered three-cell input uses production cell-centre features with the unchanged fixed N64 scaling, agreed repeated-centre endpoint rule, and no extra input quantities; identical construction is available for fitting and normal actor inference.
- [ ] #2 Retained N256/N64/N128 data identities, target definition and TASK-76 full-cell near-region weighting are verified; no interpolated velocity or coordinate-derived feature substitutes are introduced.
- [ ] #3 Before fitting, development-only diagnostics compare separation of the previously troublesome near-wall/centreline pairs under scalar and stencil inputs; conclusions distinguish suggestive evidence from a representability proof.
- [ ] #4 Six declared fits retain TASK-76 activations, hidden widths, seeds, action bounds, optimizer, validation cadence, stopping rules and <=300000-update budget; input-width and parameter-count changes are explicitly reported with no undeclared retries or sweeps.
- [ ] #5 N64 alone determines checkpoints and activation selections using TASK-76 scoring, gates and deterministic ties, retaining best-overall diagnostics separately from qualifiers; selections are frozen before N128 comparison and N128 outcomes cannot trigger tuning or replacement.
- [ ] #6 All-seed reporting compares scalar and stencil raw/applied whole/near RMSE and maximum errors, curves, selected updates, stopping reasons, clipping and input coverage; endpoint versus interior errors and cross-mesh performance are distinguished.
- [ ] #7 N128 is explicitly labelled a previously inspected cross-mesh assessment; successful fitting is not presented as proof of physical validity, coupled-flow stability, or RL readiness.
- [ ] #8 Automated tests cover stencil ordering and endpoints, feature scaling, mesh-dependent construction, normal-path prediction and export/reload agreement, incompatible scalar/stencil metadata rejection, selection isolation and historical scalar/default compatibility.
- [ ] #9 A prelaunch record freezes source/data identities, commands, output location, seeds, fit and time/storage budgets, and failure/pause rules; TASK-77 review and separate implementation/launch approvals are recorded before their respective phases.
- [ ] #10 Publish a reproducible comparison and explicit successful, failed or inconclusive outcome while preserving TASK-76 evidence; no coupled stencil solve, additional reference mesh or RL experiment runs under this scope.
<!-- AC:END -->
