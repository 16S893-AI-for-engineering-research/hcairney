---
id: TASK-78
title: Assess three-cell state-input stencils for Van Driest actor pretraining
status: Done
assignee:
  - '@pi'
created_date: '2026-10-18 17:41'
updated_date: '2026-10-18 20:03'
labels: []
dependencies:
  - TASK-77
references:
  - TASK-76
  - python/channel_rans/state_pretrain.py
  - TASK-77
  - docs/task-78-results.md
documentation:
  - docs/task-78-results.md
ordinal: 77000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-76 scalar fits failed coefficient qualification, with nearby near-wall and centreline scalar inputs requiring different targets; this suggests local information may help but does not prove a fundamental scalar-input limitation. TASK-77 is now complete and its results have been reviewed with the user: none of the 12 coupled N64 diagnostic solves converged (six reference starts exhausted solver retries; six production starts exhausted callback budgets). These outcomes motivate continuing to TASK-78, not a proof that stencils will succeed or that scalar actors can never work. Evidence: runs/task-77/coupled-v1/report/report.md and report/all-cases.json.

Agreed actor input: ordered three cell-centre values [x_(i-s), x_i, x_(i+s)], where x is the existing production log1p(abs(U_y)*y^2/nu) feature mapped using the unchanged fixed TASK-75 N64 scale for every component and mesh. For each out-of-range neighbour index independently, substitute x_i; do not clamp to another cell, reflect, interpolate or average blocks. No coordinates, spacing inputs, extra gradients or more than three input values.

Training uses only the retained own-state N256 dataset, augmented with strides s=1,2,3,4: four examples per centre, each with the unchanged centre target C_i=0.4*(1-exp(-y_plus_i/26)). Average squared raw prediction error equally over the four strides at each centre, then apply the TASK-76 spatial loss: 0.5 width-weighted whole-channel mean plus 0.5 width-weighted near-wall mean. Near membership is centre y_plus<=50, using full member-cell widths and separate regional normalization; overlap remains intentional. Keep all four examples even when boundary substitution makes some identical. N64 checkpoint/activation selection, N128 assessment and normal actor inference use adjacent-cell stencils only (s=1). Stride-4 N256 examples roughly address the N256-to-N64 resolution ratio but do not guarantee matching physical neighbour spacing on a stretched mesh.

The controlled fitting protocol is mandatory: six CPU float64 [16,16] fits, tanh/ReLU with shared seed order 7600111/7600121/7600131, unchanged TASK-76 initialization, [0,1] action bounds, Adam and stopping/selection rules, at most 50000 updates per fit and 300000 total. Compare against retained scalar evidence by activation and seed; do not refit scalar baselines. This comparison changes both input width and training-data augmentation; neither mechanism can be credited independently. Larger parameter count, mesh-dependent spacing and boundary information from repeated values limit interpretation. N128 was previously inspected and is a cross-mesh assessment, not fresh unseen confirmation.

Explicit deliverable: extend the normal actor feature/configuration/loading path so an RL training TOML can select the three-input actor and load a compatible TASK-78 actor-only export via initial_weights. Require exact stencil order, adjacent inference rule, endpoint substitution, feature/scaling identity and architecture compatibility; preserve scalar configurations/defaults. Critic inputs remain separately configured and unchanged; whether to give the critic a stencil is a separate decision before future RL. Loadability or coefficient qualification does not establish coupled-flow stability or RL readiness.

Authorization: the user has reviewed TASK-77 and agreed to proceed with this specification and plan update only. Obtain separate explicit implementation approval before code work and separate launch approval after the prelaunch record is reviewed. No coupled stencil-network solves, new reference meshes, RL training, scalar refits, retries or outcome-driven tuning sweeps are authorized under this task.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Verify and retain identities of the existing own-state N256/N64/N128 datasets, physics, centre targets, geometry and TASK-75 fixed N64 scaling; use production features with no interpolated velocities or coordinate-derived input substitutes.
- [x] #2 Construct ordered three-value stencils with independent centre substitution for each missing neighbour. Training supplies exactly strides 1,2,3,4 for every N256 centre; N64 selection, N128 assessment and normal inference use stride 1 only. The same tested builder and feature mapping serve these paths.
- [x] #3 Preserve TASK-76 spatial weighting: average raw squared errors equally across all four strides per centre, then compute 0.5 whole plus 0.5 near width-weighted loss. Near membership is centre y_plus<=50, full cell widths, separately normalized regions with intentional overlap. Do not deduplicate boundary examples or multiply the loss by four.
- [x] #4 Before fitting, compare the previously identified troublesome N256/N64 development pairs under scalar and adjacent stencil inputs; additionally report N256 pair separations for each training stride. Retain mesh/cell identities, targets, scalar gaps, per-component absolute gaps and maximum absolute component gap as stencil distance. These diagnostics are descriptive, not new qualification gates. Any additional nearby-pair scan and exact-conflict pause rule must be declared before launch, not chosen from outcomes; no N128 diagnostic enters fitting decisions.
- [x] #5 Run exactly six CPU float64 fits with [16,16] hidden widths, tanh then ReLU, shared declared seeds 7600111/7600121/7600131, TASK-76 production initialization, baseline head and [0,1] bounds. Preserve Adam lr=1e-4, betas=(0.9,0.999), eps=1e-8, zero weight decay/dropout/gradient clipping, full batch and fixed learning rate; report input width and parameter counts. No undeclared attempts, scalar refits, retries or sweeps.
- [x] #6 Preserve validation at initialization, every 100 updates and termination; accumulated absolute 1e-6 patience-reference improvement, patience 5000, maximum 50000 updates per fit and 300000 total. Retain every new best including tiny improvements, separate best-overall/qualifying checkpoints, and do not stop merely because gates pass.
- [x] #7 N64 adjacent stencils alone determine per-fit and per-activation selections: score is maximum raw/applied whole/near RMSE; all four RMSEs must be <=0.005 and corresponding maxima <=0.02. Exact ties use earlier update then declared seed order. Freeze both activation winners or explicit no-qualifier outcomes before N128 comparison; all six selected or best-overall diagnostic checkpoints receive N128 assessment with identical coefficient gates and no tuning/reselection/replacement.
- [x] #8 Provide TOML selection of the three-input actor and actor-only initial_weights loading through normal production observation/action paths, with a documented example. Export metadata and compatibility checks preserve exact feature/scaling, ordered stencil, adjacent inference, missing-neighbour rule, architecture, action map, physics and provenance. Reject incompatible scalar/stencil configurations; retain historical scalar/default/coordinate behavior, unchanged critic inputs and fresh critic/optimizer/replay/counter initialization without launching RL.
- [x] #9 Report all-seed paired scalar/stencil raw/applied whole/near RMSE and maxima, training/validation curves, selected updates, stopping reasons, clipping and per-stride training errors. Distinguish first and last predicted cell centres separately from interior cells. Report each stencil component range and excursions against [-1,1] and its corresponding augmented N256 training-component bounds, without clipping or rescaling inputs; distinguish mesh/stride-dependent coverage.
- [x] #10 Automated checks cover strides 1-4, ordering, independent missing-neighbour substitution including very small meshes, duplicate boundary examples, unchanged scaling, spatial/stride weighting, adjacent-only evaluation/inference, export/reload and TOML normal-path parity, incompatible metadata rejection, N64-only selection and N128 isolation, fresh RL state, unchanged critic inputs and historical compatibility. Tests remain bounded software fixtures, not experimental runs.
- [x] #11 Before launch, obtain approval of a record freezing source/software/data identities, exact commands, exclusive output location, seeds, six-fit/update limits, wall-time/storage caps and failure/pause rules. Failure to qualify is an allowed outcome and does not block remaining fits; software errors, invalid/nonfinite inputs or outputs and budget breaches pause for review. Preserve partial evidence with no automatic retries. Record the completed TASK-77 review and separate implementation/launch approvals before their respective phases.
- [x] #12 Publish a reproducible all-six comparison preserving TASK-76/77 evidence. Report relative improvement against same-activation/same-seed scalar baselines separately from qualification: coefficient-fitting success means at least one frozen activation selection passes all N64 and N128 coefficient gates; no passing selection means qualification failed; incomplete/invalid evidence is inconclusive. Label every activation/seed outcome, N128 as previously inspected, and all exports as not coupled-flow-tested/not RL-ready. Do not infer physical validity, attribute gains solely to stencil width, or run coupled stencil solves, new references or RL under this scope.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Implementation plan and task-specific documentation match the agreed final scope; implementation and experimental launch approvals, including explicit time/storage limits, are recorded separately.
- [x] #2 Retain reproducible source/software/configuration/data identities, augmented-data construction and weighting metadata, commands, all attempts, curves/checkpoints, immutable selection freeze and all-six N128 results in a new task-specific output location; preserve TASK-76/77 artifacts unchanged.
- [x] #3 Focused and relevant regression checks pass; retain test results separately from the six scientific fits and demonstrate TOML selection/loading and normal-path export parity without RL or coupled-flow launch.
- [x] #4 Publish reviewed results and limitations with paired scalar comparisons, component/stride coverage, endpoint/interior errors, per-activation qualification and explicit success/failure/inconclusive outcome; include configuration/export documentation and no RL-ready or physical-validation claim.
- [x] #5 Account for actual fits, updates, elapsed time, storage and every partial/failed attempt against approved caps; list missing evidence and follow-up decisions, including critic stencil support and coupled-flow assessment before future RL.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. After explicit implementation approval, inspect current actor feature/configuration, model, export, TOML, fitting and reporting paths plus retained TASK-76/77 evidence. Confirm TASK-77 review is satisfied (12/12 nonconverged) and preserve historical datasets/results and production defaults. Record exact source/data identities and any unresolved prelaunch diagnostic/pause choices.
2. Add bounded tests first for a shared ordered stencil builder, strides 1-4, independent centre substitution, very small meshes, repeated boundary examples, fixed scaling and analytic equal-stride/whole-near weighting. Reuse retained N256 centre targets and features without new solves; ensure N64/N128 and normal inference request stride 1 only.
3. Extend actor observation metadata, model input width, TOML configuration and actor-only export/initial_weights loading for the three-input actor. Preserve scalar/coordinate defaults and independently configured critic inputs; test strict metadata rejection, normal observation/action prediction parity and fresh RL initialization without RL launch.
4. Adapt TASK-76 fitting, deterministic checkpoint tracking and frozen selection to augmented N256 full-batch loss with unchanged six-fit protocol. Add declared development-pair scalar/component/max-gap diagnostics, augmented component coverage and isolated N128 assessment; test that neither assessment nor diagnostic outcomes silently change selection or trigger attempts.
5. Build task-specific approval-gated fit/assessment and read-only reporting commands, exclusive output reservation, complete attempt accounting and pause/no-retry controls. Produce readiness documentation freezing exact commands, source/data hashes, seeds, full protocol, output location, proposed time/storage budgets and failure rules. Run focused and relevant regressions, then stop for explicit implementation review/launch approval; launch nothing during infrastructure work.
6. After separate approval of the frozen prelaunch record, run development diagnostics and exactly six N256 augmented fits within approved limits. Retain all attempts/curves/best snapshots, continue through ordinary nonqualification, and pause on declared invalidity/errors/nonfinite values or budget breaches without automatic retry. Freeze N64-only activation winners or no-qualifier outcomes.
7. Assess all six frozen selected/diagnostic checkpoints on adjacent N128 stencils without tuning or replacement. Verify normal-path exports/TOML loading using bounded inference only; label coefficients-qualified versus diagnostic artifacts, all explicitly untested in coupled flow and not RL-ready.
8. Publish paired all-seed scalar/stencil metrics, stride/component coverage, separate first/last/interior errors, learning and stopping evidence, budget accounting and outcome labels. Explain that input width and spacing augmentation changed together, N128 was previously inspected, and TASK-77 nonconvergence motivated but does not validate this proposal. Complete acceptance/DoD review from evidence; leave any coupled stencil solve, critic-input expansion or RL experiment to a separate approved decision.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Specification and plan update approved in this conversation. TASK-77 is complete: all 12 cases were nonconverged (six retries_exhausted reference starts and six callback_budget_exhausted production starts). User review supports proceeding to TASK-78, without claiming scalar impossibility or stencil success. Agreed N256 training strides 1-4 with equal per-centre stride averaging, adjacent-only evaluation/inference, explicit TOML actor selection/loading and unchanged critic inputs. This request authorizes Backlog updates only; implementation and experimental launch remain separately unapproved.

User explicitly approved implementation in the current conversation, through the separate launch approval gate only. No experimental launch is approved. Executing existing plan steps 1–5; preserve TASK-76/77 evidence.

Implementation steps 1–5 complete; stopped at launch gate. Shared ordered stencil builder, equal-stride loss using retained scalar features, normal TOML actor selection/strict actor-only loading, preserved scalar defaults and critic inputs, reused TASK-76 optimizer/checkpoint loop, exclusive approval-gated runner, N64 freeze before all-six N128 assessment, and paired reporting implemented. docs/task-78-readiness.md documents exact commands and proposed caps (21600 s fitting+assessment, 1800 s report, 1 GiB task storage). Declared development pairs: zero-based N256 [29,255], N64 [18,63]; no additional nearby scan or exact-conflict pause rule. Bounded checks: 391 passed, 31 deliberately deselected to avoid RL/coupled-flow execution; command and output in docs/task-78/. Prelaunch record docs/task-78/prelaunch.json SHA256 4973909759fb3228c9825b24cd969795d4ab9624edd97fbe40020f0bc8654e15 freezes 71 source and 18 input identities, software, budgets and approval template=false. Verified identity still matches and runs/task-78/pretrain-v1 does not exist. No TASK-78 scientific fits, new references, coupled stencil solves, scalar refits or RL were launched; TASK-76/77 evidence unchanged. Earlier plan-only authorization note is superseded only for implementation by current user approval; separate experimental launch remains NOT APPROVED. Remaining scientific acceptance criteria/DoD stay open.

User separately approved TASK-78 experimental launch and proposed caps (six fits/300000 updates, 21600 s worker, 1800 s report, 1 GiB total). Prelaunch SHA256 4973909759fb3228c9825b24cd969795d4ab9624edd97fbe40020f0bc8654e15 and safe inspection matched exactly; output absent. Launch approval recorded in runs/task-78/approval-launch.json. Starting approved worker, no retries.

Approved six-fit launch and read-only report completed without failures or retries: runs/task-78/pretrain-v1/summary.json and report/report.md. Exit codes 0/0; 6 fits, 135600 attempted/completed updates, 393.24 s worker, ~26.1 MB total including report (<1 GiB). Probed progress every 60 s. N64-selected tanh seed 7600111 and ReLU seed 7600131 both pass N64 and previously inspected N128 coefficient gates; all six selected checkpoints pass both. Outcome: coefficient fitting success only, not coupled-flow tested or RL-ready. Freeze SHA256 8e85e10f1b01fe9b70249a95df951712e06a41f0d6592f2e6360130c6d509a6e; six exports and 144 paired metric rows in report. No new references, coupled solves, scalar refits, or RL. Pending user review before any further experiments.

User reviewed the coefficient-fitting report and authorized TASK-78 closure. Final review: verified approval/manifest/prelaunch identities, unchanged retained input hashes, six attempt records and selected checkpoint hashes, all six complete curves with initialization/cadence/termination, immutable N64 freeze and six N128 assessments, report comparisons, zero failed updates/failure files, 135600 attempted/completed updates, 393.24 s worker, 26044205 bytes total and exit codes 0/0. Reviewed unexpected N256 last-cell adjacent error and per-stride variation in docs/task-78-results.md; original readiness source snapshot retained in run inputs/72. Bounded tests remain 391 passed/31 deselected. No coupled-flow or RL inference follows.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented and reviewed three-cell actor pretraining and actor-only TOML loading. All six controlled fits completed (135600 updates, no failures); both frozen activation winners and all six selected checkpoints passed N64 and previously inspected N128 coefficient gates. Verified against retained scalar baselines and source/data identities; 391 bounded tests passed. See docs/task-78-results.md and runs/task-78/pretrain-v1/report/report.md for comparisons, N256 endpoint caveat and limits. Not coupled-flow-tested or RL-ready; later experiments need separate approval.
<!-- SECTION:FINAL_SUMMARY:END -->
