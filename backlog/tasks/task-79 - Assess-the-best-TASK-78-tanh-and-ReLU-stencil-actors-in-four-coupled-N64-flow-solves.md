---
id: TASK-79
title: >-
  Assess the best TASK-78 tanh and ReLU stencil actors in four coupled N64 flow
  solves
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-18 20:03'
updated_date: '2026-10-18 20:18'
labels: []
dependencies:
  - TASK-78
references:
  - TASK-77
  - TASK-78
  - python/channel_rans/coupled_assessment.py
  - scripts/run_task77_coupled.py
  - scripts/report_task77_coupled.py
documentation:
  - docs/task-77-readiness.md
  - docs/task-78-readiness.md
  - runs/task-78/pretrain-v1/report/report.md
ordinal: 78000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-78 preliminarily succeeded at coefficient fitting: its frozen tanh and ReLU activation winners pass the N64 and previously inspected N128 coefficient gates, but neither has been tested in coupled flow. TASK-77 scalar actors failed to converge in all 12 cases; that motivates this assessment but predicts neither stencil success nor failure. Determine whether the two existing winners reach a steady N64 flow and agree with the retained Van Driest reference when coefficients respond to evolving velocity. Keep convergence, velocity agreement and coefficient accuracy separate.

Agreed scope: exactly four cases, using tanh seed 7600111/update 17700 and ReLU seed 7600131/update 11400, each from the retained N64 converged Van Driest reference velocity and the standard production starting velocity. Preserve TASK-78 selection freeze SHA256 8e85e10f1b01fe9b70249a95df951712e06a41f0d6592f2e6360130c6d509a6e and verify actual checkpoint/export hashes before launch. N64 only; no N128 solves, new references, replacement checkpoints, all-seed sweep, refitting, RL, critic changes or outcome-driven solver tuning.

Use unchanged TASK-77 physics, mesh, action bounds and solver controls, including 20000 step attempts, 600 seconds per case and existing callback/physical-time/convergence limits. Agreed task-specification caps: 3600 seconds total including execution/reporting overhead and 1073741824 bytes (1 GiB) storage. Ordinary nonconvergence and per-case timeout do not block independent cases. No automatic reruns; internal solver retries remain part of the unchanged controls. Pause on software errors, invalid/nonfinite values or storage breaches; stop at the total time limit and retain partial evidence. Finite input excursions alone are not failures.

Authorization: user approved task creation and this scope only. IMPLEMENTATION NOT APPROVED. EXPERIMENTAL LAUNCH NOT APPROVED. TASK-78 final review/closure remains a dependency. Obtain explicit implementation approval before code work; after implementation, present and obtain separate approval of a frozen prelaunch record before any experimental solve. Record the researched implementation plan when the task is activated, as required by the project workflow. A successful assessment applies only to these four declared cases, not general stability, physical validation or RL readiness.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Before launch, verify and freeze the two TASK-78 activation-winner checkpoint/export hashes, selection provenance, retained N64 reference and production initial-state identities, and exactly four declared cases. No flow-result-based reselection or replacement is permitted.
- [ ] #2 Normal production inference recomputes ordered adjacent-cell stencil inputs and coefficients from every evolving velocity callback with frozen weights. Preserve TASK-78 independent centre substitution for missing neighbours, fixed TASK-75 scaling, feature identity, architecture, physics and action bounds. No exploration, learning, input clipping or rescaling occurs.
- [ ] #3 A separately approved prelaunch record freezes source/software/input identities, exact commands, exclusive output location, all four cases, unchanged TASK-77 solver controls and convergence/comparison rules, 20000 step attempts and 600 seconds per case, 3600 seconds total including execution/reporting overhead, 1 GiB storage, and pause/continue rules. Implementation and launch approvals are recorded separately; task creation is neither approval.
- [ ] #4 All four case slots are accounted for, including failed, incomplete and unattempted cases. Retain available residual/convergence histories, accepted/rejected steps, callback counts, elapsed time, termination reasons and partial failure evidence. Continue independent cases after ordinary nonconvergence or per-case timeout, pause for software errors/invalid or nonfinite values/storage breaches, and stop at the total time limit. No undeclared reruns or outcome-driven tuning occur.
- [ ] #5 Convergence requires steady_converged and final maximum cell residual/G <=1e-8 with unchanged TASK-77 steady controls. For converged cases, report width-weighted whole-channel velocity RMSE <=0.1 U+ and maximum error <=0.5 U+ as separate velocity gates. Report near-wall errors, bulk velocity, U+ profiles and paired-start final-state differences descriptively, without extra thresholds. Nonconverged final profiles are diagnostic only and cannot pass flow-agreement checks.
- [ ] #6 Report final raw/applied coefficient whole/near RMSE and maxima, turbulent viscosity, action-bound clipping and coefficient changes from reference-state predictions. Preserve TASK-78 coefficient gates (all four RMSEs <=0.005 and corresponding maxima <=0.02) as an outcome separate from convergence and velocity agreement.
- [ ] #7 Monitor each of the three stencil components separately throughout inference, including rejected solver candidates, and provide a separate final-state summary. Retain component minima/maxima and cell fractions outside both [-1,1] and exact corresponding augmented N256 training-component bounds, with documented aggregation. Do not flatten away component identity, clip/rescale inputs or treat finite excursions alone as failure.
- [ ] #8 Bounded automated checks cover retained stencil winner loading, evolving-state production inference, adjacent order and boundary substitution, component-wise monitoring, velocity/coefficient metrics, separate outcome gates, approval refusal and pause/continue/no-rerun accounting. Preserve historical scalar compatibility and TASK-76/77/78 artifacts and selections.
- [ ] #9 Publish a reproducible all-four-case report with convergence and budget accounting, separate velocity/coefficient outcomes, velocity/coefficient profile plots, input coverage, paired-start comparisons and limitations. Failures and incomplete cases remain visible. No RL, N128 solve, new reference, refit or physical-validation/RL-readiness claim occurs under this task.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Before implementation, review TASK-78 completion evidence and current production paths, obtain explicit implementation approval, activate the task and record the researched implementation plan. Obtain separate prelaunch approval before any experimental solve.
- [ ] #2 Retain reproducible source/software/configuration/input identities, commands, winner provenance, initial-state identities, frozen approval and complete attempt accounting in a new exclusive task-specific output location; preserve TASK-76/77/78 evidence unchanged.
- [ ] #3 Focused software and relevant compatibility checks pass, with commands and results retained separately from experimental evidence. No experimental solve is launched as an approval-free test.
- [ ] #4 Account for actual cases, elapsed time and storage against agreed limits, including partial/failed attempts and reporting overhead. Document missing evidence, cap breaches or unattempted cases without inventing terminal counters or deleting evidence to continue.
- [ ] #5 Review the four-case report against acceptance criteria and record success, failure or inconclusive findings separately for convergence, velocity and coefficients. Document limitations and any proposed follow-up without automatically expanding scope or launching further work.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
## Authorization and researched starting point

This is a planning-only update. TASK-79 remains To Do and unassigned; neither implementation nor experimental launch is approved. After explicit implementation approval, assign/activate the task and execute steps 1–6 only. Stop for a separate, identity-bound prelaunch approval before step 7. No experimental solve is an approval-free software test.

Research reviewed TASK-78's completed task and user closure notes, docs/task-78-results.md, docs/task-77-readiness.md, docs/task-78-readiness.md, and the retained TASK-78 report. TASK-78 is Done, so its closure dependency is satisfied. Reviewed current production observation/loading/snapshot paths, stencil_pretrain.py, state_pretrain.py, coupled_assessment.py, both TASK-77 scripts, run_task78_pretrain.py, state_protocol.py and existing coupled-assessment tests. Current HEAD during research: 402c4db. This research is not a frozen prelaunch source record.

Read-only byte hashing confirmed selection freeze 8e85e10f1b01fe9b70249a95df951712e06a41f0d6592f2e6360130c6d509a6e and these retained identities (reverify before launch):
- tanh-s7600111, update 17700: fit/tanh-s7600111/selected.pt SHA256 4a763be3fdb23d631fcb0371870237a9f7581468e346a154ef928db749ffec9d; assess/tanh-s7600111-actor.pt SHA256 fd605626f26a69c985a3892dd8ce413df4aebcea7f19018d2457c2b6e92094e1.
- relu-s7600131, update 11400: fit/relu-s7600131/selected.pt SHA256 bb07f82690214216edf7d35e7400400a0d360fa9bea96ec8cc2c31c1e18c5f6a; assess/relu-s7600131-actor.pt SHA256 d61989c27344e0f046dbd7cc8f4571f2bbeb5cc34b1dc90388b1b479d72f85e9.
Paths above are relative to runs/task-78/pretrain-v1. Hashes match the frozen winner and assess/summary.json records. N64 reference runs/task-76/pretrain-v1/references/validation/{arrays.npz,identity.json} SHA256s are respectively 8d435cfff01fa5fff6d65396ab352917313741f2539fe187fd2329f1f62d792e and c313d947b4af8c295b3f9fd04aa627e2ba87eb4ade93cc017abe2b15c028d31f. Production start docs/task-22/initialization.json SHA256 is 052482eb732560af6e9852adc22f50c39e509c410d84636b464fb048d5903d6e.

Concrete reuse/gaps: FrozenActor and ActorCoordinates.build already support evolving adjacent stencil inference; no new feature/model/critic design is needed. coupled_assessment.input_summary currently ravels inputs, final_metrics calls scalar pre.assess, and TASK-77 loading expects scalar records. TASK-77's launcher covers execution only, not subsequent reporting; its reporter has scalar-only coverage, no profile plots, and hides coefficient gates for nonconverged cases. Do not repurpose historical TASK-77 commands/configuration or evidence to silently mean TASK-79.

## Implementation sequence — only after approval

1. Establish task-specific configuration and safe inspection. Add configs/task79-coupled-v1.json, scripts/run_task79_coupled.py, scripts/report_task79_coupled.py, tests/python/test_stencil_coupled_assessment.py and docs/task-79-readiness.md; make only narrowly tested, backward-compatible shared-helper changes. Reuse TASK-77 numerical controls and inference rather than introducing a new solver path. Declare exactly this order: tanh reference, tanh production, ReLU reference, ReLU production. Proposed exclusive output runs/task-79/coupled-v1 is currently absent; inspection must create no experimental output and launch must refuse any existing output, including partial attempts.

2. Verify the two existing selections, not choose new ones. Read the retained results/freeze/assessment identities and validate the fixed winners, selected updates and actual checkpoint/export bytes. Reuse TASK-78 strict selected_actor/actor_from_record contracts; load actor-only exports for execution and check checkpoint/export weight and bounded prediction parity. Do not pass stencil records into the scalar loader. Validate export selection provenance, fixed TASK-75 scale, ordered adjacent rule, independent centre substitution, CPU float64 [16,16] architecture, physics and [0,1] action map. Load/reconstruct retained N64 and N256 datasets with existing identity checks; compare production-start geometry/physics and freeze exact initial arrays. Never generate a reference, load N128 for assessment, refit or reselect.

3. Add tests first for component-aware production monitoring, then implement it. Retain scalar helper defaults/results. At every solver callback use FrozenActor.build_observations on the supplied evolving velocity and evaluate frozen weights without exploration, learning, input clipping or rescaling. Emit three named/ordered component summaries, each with extrema and unweighted cell fractions outside [-1,1] and its own exact augmented N256 bounds. Recompute bounds using the shared stencil builder over all four training strides, retaining duplicates. Research reproduced bounds: left/centre [-0.9921558067420875, 0.9996404474460869], right [-0.9349548809481996, 0.9996404474460869]; freeze exact computed values, not rounded text. Preserve callback order/count/time and clipping separately. Streaming report aggregation uses global component extrema plus equal-callback mean and maximum cell fractions, never flattening components or elapsed-time weighting. Include rejected Picard candidates naturally by monitoring every callback; final-state inference has its own summary and does not inflate callback counts. Finite excursions alone do not pause.

4. Add/test stencil-aware final metrics while preserving independent outcomes. Route coefficient assessment through stencil_pretrain.assess (adjacent inputs), not scalar pre.assess. Reuse width/near weights: centre y+<=50, full member widths, separate regional normalization. Convergence requires steady_converged AND final maximum residual/G<=1e-8; only then can whole velocity RMSE<=0.1 U+ and maximum<=0.5 U+ pass flow agreement. Report near errors, bulk velocity and paired-start differences descriptively. Retain raw/applied coefficient whole/near RMSE and maxima and their separate <=0.005/<=0.02 gate even when a final state is nonconverged, explicitly diagnostic in that case. Preserve raw/applied profiles, turbulent viscosity, clipping and changes from reference-state actor predictions. Do not mislabel nonconverged profiles as converged references when reusing numerical reconstruction. Check all combinations of convergence/velocity/coefficient gates and threshold boundaries; coefficient success never implies flow success.

5. Build approval-gated orchestration and bounded evidence retention. Freeze unchanged TASK-77 physics/N64 tanh mesh and state_protocol.NUMERICS/TERMINATION: backward Euler dt 40, Picard residual 1e-9, relaxation 0.7, 100 iterations, 12 internal retries, 20000 step attempts, physical time 10000, observation interval 40, residual/profile tolerances 1e-8, three consecutive intervals, 100000 callbacks; 600 seconds per case including startup/loading. Enforce one 3600-second launch-to-report deadline including input copies, process overhead and reporting, not a second independent report allowance. Supervise reporting under the remaining shared deadline and storage checks; retain elapsed/deadline evidence so a standalone report cannot reset the budget. Monitor 1073741824 bytes across runs/task-79, including copies/logs/approval/report; treat this as a monitored pause threshold, disclose possible write-burst overshoot and never delete evidence to continue. Stop subprocess groups on timeout/interruption. Record attempt markers before starting and exactly one attempt per slot. Continue after ordinary nonconvergence or per-case timeout; pause on software/identity errors, invalid/nonfinite data or output, unexpected reasons and storage breaches; stop at total deadline. Reuse must_pause classification, preserving internal retries but no automatic relaunch/resume/replacement. Preserve scalar residual histories, accepted/rejected steps when available, callback counts, consoles, elapsed time and partial JSONL tails; unknown terminal counters remain unavailable. Distinguish attempted/incomplete from never-attempted slots, and retain partial failure evidence even if the report cannot complete within the cap.

6. Complete bounded checks and freeze the prelaunch review record, then STOP. Fixtures cover retained-winner loading/parity, two evolving velocity arrays producing production-path stencil inputs/actions, adjacency/order and independent endpoint substitution including tiny meshes, distinct component bounds/fractions, rejected-candidate monitoring, separate final summaries, analytic width-weighted metrics, independent gates, approval/identity/budget refusal, all-four accounting, timeout continuation, pause, shared execution/report deadline, storage breach, interrupted reporting and no rerun. Use fake clocks and tiny subprocess/file fixtures rather than Solver.solve_to_steady or selected-actor experimental solves. Run focused tests plus explicitly bounded scalar/stencil/loading/configuration/snapshot regressions; audit collection rather than indiscriminately running RL/coupled fixtures. Retain exact commands/results separately from experimental evidence; run compilation and git diff --check. Freeze source/config/test/report hashes, compiled extension and software/thread identities, retained input/checkpoint/export identities, case order/starts, controls, gates, budgets, failure rules, exclusive output and exact inspect/launch/report commands in docs/task-79/prelaunch.json. Approval must bind this exact record and separately record implementation versus launch instructions; task creation or plan approval grants neither. Any identity change requires reinspection/review. Present readiness and obtain explicit launch approval; no real assessment before that approval.

## Execution/reporting — only after separate frozen-record approval

7. Reinspect and compare identities immediately before launch; reserve the exclusive directory and retain source/input bytes, working-tree patch, manifest, user approval and commands. Execute the four declared slots once under the shared budgets and rules above. Do not launch an extra solve to debug, replace, tune or recover an outcome. On interruption/cap/pause, preserve available evidence and mark every remaining slot appropriately; no automatic rerun.

8. Generate a solver-free reproducible report from retained evidence within the same total deadline/storage cap. Publish all four slots, attempts, status/reason, residual histories, counts, elapsed/storage accounting, coverage by component throughout callbacks and separately at the final state, and independent convergence/velocity/coefficient outcomes. Plot available U+ and raw/applied coefficient profiles against retained reference/target with nonconverged states visibly diagnostic; never invent missing profiles. Provide paired-start differences when final states exist, qualifying comparisons by convergence and marking missing pairs unavailable, without new thresholds. Retain machine-readable metrics and plot data alongside Markdown. Use exploratory plot styling consistent with existing reports; publication styling is not required. Report completed/nonconverged/incomplete/unattempted cases and missing evidence or cap breaches even if findings are inconclusive. Review acceptance criteria/DoD against actual evidence and obtain user outcome review before closure. Conclusions apply only to these four N64 cases: no general stability, physical validation or RL-readiness claim, and no N128 solves, new references, refitting, critic changes or expanded experiment follows automatically.

Activation: user explicitly approved implementation and requested return before solves. Execute researched steps 1–6 above only; re-review current production and TASK-78 completion evidence before changes. Launch remains unapproved.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning-only research requested by the user: reviewed completed TASK-78 and current production/assessment code, verified both frozen winner checkpoint/export hashes against retained records, and recorded the implementation sequence and identified gaps. No code changed, tests or solves launched, status/assignee changed, or implementation/launch approval inferred.

User approved TASK-79 implementation in this conversation, explicitly requiring return for review before launching solves. This supersedes the earlier implementation-not-approved note only; experimental launch remains NOT APPROVED.
<!-- SECTION:NOTES:END -->
