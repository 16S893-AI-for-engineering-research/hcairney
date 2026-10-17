---
id: TASK-76
title: >-
  Pretrain scaled scalar-state actors and assess input ambiguity for RL
  initialization
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-17 02:02'
updated_date: '2026-10-17 03:51'
labels: []
dependencies:
  - TASK-75
references:
  - TASK-72
  - TASK-74
  - TASK-43
  - TASK-45
documentation:
  - docs/task-72-results.md
type: task
ordinal: 75000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Determine whether the existing scalar state input can accurately initialize a Van Driest-like actor, and identify evidence that could justify a later wider stencil. Use TASK-75 fixed scaling of log1p(abs(U_y)*y^2/nu), always retaining its N64 reference scale across meshes. Scalar chi is zero at both physical endpoints although their target coefficients differ; exact boundary-point coefficient requirements are excluded because networks predict at cell centres. Nearby-input/conflicting-target analysis must distinguish representational ambiguity from optimization or capacity limitations. A poor coefficient fit near the low-shear centreline need not imply a large velocity error. Wider stencils are explicitly out of scope.

Agreed data protocol: converged Van Driest N256 training, retained matching N64 production-mesh validation/checkpoint and seed selection, and converged N128 held-out coefficient assessment. Use matching physical parameters and mesh-generation family; build each mesh input from its own converged cell-average velocity through the production feature builder, not interpolated coordinate surrogates. Target C(y_plus)=0.4*(1-exp(-y_plus/26)); physical parameters match the retained reference (TASK-72 Re_tau=546.73907, verify exact reference identity). Use cell centres only. Training raw-output loss is 0.5*MSE_whole+0.5*MSE_near, each weighted by cell widths within its region; near wall is y_plus<=50 and regional overlap is intentional. Freeze the exact partial-cell/region weighting convention before launch. Report width-weighted RMSE and pointwise maximum errors for raw and applied coefficients.

Fit [16,16] tanh and ReLU actors with bounds [0,1], three declared fresh shared seeds per activation, six fits total. Reuse TASK-72 Adam settings (lr=1e-4, betas=(0.9,0.999), eps=1e-8, zero weight decay, full-batch fixed learning rate, no dropout); validate at initialization, every 100 updates and termination. Meaningful improvement is an accumulated absolute 1e-6 reduction against the stored patience reference; patience 5000 updates, ceiling 50000. Save every new best even below the patience threshold; track best overall and best qualifying separately. Score is maximum raw/applied whole/near validation RMSE. Qualification requires all corresponding RMSE<=0.005 and maximum absolute error<=0.02. Select lowest-score qualifying checkpoint per fit and then per activation, with earlier-update and declared-seed-order exact ties. Passing gates does not stop fitting. Freeze both activation selections, or explicit no-qualifier outcomes, before inspecting N128 assessment results. No hidden retries, relaxed gates or outcome-driven replacement.

Assess all six per-fit selected checkpoints; nonqualifiers retain best-overall diagnostic checkpoints. Apply the same coefficient gates on held-out N128. Separately check each frozen activation winner through normal coupled N64 solver runs from both the reference Van Driest velocity and standard production initial condition. Freeze solver settings, convergence/flow acceptance criteria and initial-state identities before launch, reusing project tolerances where applicable. Report convergence, velocity errors and coefficient changes separately from frozen-state fitting; post-fit outcomes cannot reselect winners. If an activation has no qualifying candidate, record why its qualified-winner solver checks are blocked rather than promoting a failure.

Deliver state-compatible actor-only exports and experiment-TOML initialization support, with fresh critic, optimizers, replay and counters for future RL. Investigation completion does not require successful actors: report a supported scalar-input limitation or an explicitly inconclusive result if necessary. Only winners passing coefficient and solver checks may be labelled RL-ready; numerical qualification is not physical validation or proof of stable/improving RL.

Authorization: task creation and requested planning only. Obtain implementation approval, then separate explicit launch approval for dense reference solves, the six fits and reconvergence checks. Freeze commands, budgets, seed/source identities and storage cap before launch. No source edits or experiments are authorized now; no RL training is in scope.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 N256 training, N64 validation and N128 held-out reference datasets use matching physics/mesh family and their own converged cell-average states, with production feature reconstruction and the unchanged TASK-75 N64 scale; inputs, targets, geometry and convergence evidence are retained.
- [ ] #2 Scalar-input ambiguity diagnostics examine nearby or repeated inputs with conflicting targets and spatial locations on declared development data; held-out diagnostics occur only after selection freeze. Results distinguish input limitations from fitting/capacity uncertainty and exclude exact boundary coefficient requirements.
- [ ] #3 All six declared [16,16] tanh/ReLU fits use the same frozen regional cell-width weighting, target, action bounds, seed list, optimizer and stopping protocol; raw/applied whole/near metrics and pointwise maxima are reported.
- [ ] #4 Checkpoint/seed selection uses only N64 validation, declared score/gates and deterministic ties; best-overall and best-qualifying states are separate, tiny improvements are retained, and held-out or reconvergence results cannot alter selection or trigger undeclared retries.
- [ ] #5 Activation selections are frozen before N128 assessment; all six selected or failed diagnostic candidates receive held-out reporting. Qualified exports require raw and applied whole/near RMSE<=0.005 and maximum error<=0.02 on validation and held-out meshes; failure never silently relaxes gates.
- [ ] #6 Each eligible frozen activation winner receives separate N64 reconvergence checks from both declared initial states using prelaunch-frozen settings and pass criteria; convergence, velocity and coefficient changes are reported, including failures or blocked checks.
- [ ] #7 State actor exports and TOML initialization preserve architecture, weights, action bounds, exact scaling/feature definition and provenance; normal observation/action paths reproduce predictions after reload, reject incompatible inputs or exports, and initialize fresh critic/optimizer/replay/counters without launching RL.
- [ ] #8 All-seed reports include learning curves, chosen updates, stopping reasons, raw/applied ranges, clipping, input coverage and excursions, spatial errors, ambiguity evidence and failure accounting; conclusions separate coefficient fitting, coupled flow behavior and physical validity.
- [ ] #9 Automated tests cover weighting, scoring, stopping/selection, held-out isolation, export reload parity, TOML initialization compatibility and failure handling; relevant regressions preserve TASK-72 artifacts, existing coordinate initialization and production defaults.
- [ ] #10 Implementation and experimental launch approvals are separately recorded before their phases; work remains within frozen budgets, reports all attempts, adds no wider stencil and launches no RL experiments. Outcome explicitly distinguishes completed investigation, qualified actors and unresolved limitations.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Persist exact reference/solver configurations, source/software identities, commands, seeds, initialization details, data hashes, weights, selection freeze and all experiment attempts in a new task-specific location.
- [ ] #2 Retain all-seed metrics and plots, reference convergence evidence, reconvergence results and export-reload checks; enforce and report the declared storage and computational budgets.
- [ ] #3 Record software-test results separately from reference solves, pretraining and post-fit solver checks; explicitly list missing evidence, blocked checks and failed candidates.
- [ ] #4 Publish an investigation report with a justified scalar-input conclusion or explicit uncertainty, and a qualified-actor handoff with usable TOML initialization examples when actors pass; diagnostic failures must not be presented as RL-ready.
- [ ] #5 Review scope and compatibility, preserve historical artifacts/defaults, and document any proposed stencil follow-up without implementing it or running RL.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. After approval and TASK-75 completion, inspect current pretraining, feature, solver, export and TOML initialization paths; revalidate this plan and identify reusable TASK-72 machinery without changing historical evidence.
2. Freeze reference configurations and cell-width/near-region weighting rules; implement test-first data, metrics, ambiguity diagnostics and deterministic selection/stopping helpers. Preserve N128 isolation from tuning and checkpoint selection.
3. Extend fitting/export tooling to use production state observations and TASK-75 metadata; add state-actor TOML loading with strict compatibility and fresh RL state. Verify bounded software fixtures without experimental training or RL launches.
4. Prepare a launch-readiness record: N256/N128 solve configurations, verified N64 reference, six fresh seed identities, training protocol, deterministic ties, selected-winner reconvergence settings for both starts, explicit flow gates, commands, output paths and storage/compute budgets. Run focused/relevant regressions and obtain separate launch approval.
5. After approval, generate converged dense references and preserve all attempts; keep held-out outcomes sealed from fitting decisions. Audit development-set input/target ambiguity before fitting. Pause for review if reference convergence or representability issues invalidate the frozen protocol; do not change it silently.
6. Execute six fits sequentially within at most 300000 Adam updates; retain curves, selected/best states and failure/stop records. Freeze activation winners or explicit no-qualifier outcomes using N64 validation alone.
7. Assess all six per-fit selected or diagnostic checkpoints on N128, then perform the separately declared N64 reconvergence checks for eligible frozen winners. Report failed gates without seed substitution, relaxed tolerances or additional unauthorized experiments.
8. Independently reload qualified actor exports through normal observation/action and TOML initialization paths. Publish all-seed fitting/ambiguity/flow evidence, qualified handoff or supported failure/inconclusive conclusion, complete accounting and follow-up recommendations. Do not implement a wider stencil or launch RL.

Implementation phase (approved in current conversation):
1. Reuse TASK-72 checkpoint tracker/Adam/gates without changing historical files; add separate state-pretraining module and phase-separated CLI.
2. Freeze centre-membership near-region rule: include full widths of cells whose centres have y_plus<=50, normalize within each region, intentional overlap. Add analytic weighting, ambiguity, selection and isolation tests first.
3. Implement retained N64 identity verification, own-state N256/N128 dataset preparation, six-fit protocol, immutable selection, held-out/flow assessment and actor-only state exports.
4. Extend existing initial_weights path by export schema, requiring exact state definition/scaling and matching physics; preserve coordinate behavior and fresh-state lifecycle.
5. Prepare configuration/readiness record and inspect-only commands; run bounded software fixtures/regressions. Stop before any experimental solves/fits and request separate launch approval.

Approved execution: verify unchanged config/source identities, bind per-phase approvals to the user continuation instruction, execute references then development audit/six fits then frozen held-out assessment and eligible coupled checks. Audit retained artifacts independently, report outcomes and missing/blocked checks, and finalize only with evidence. Stop at any specified pause condition.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implementation approved by user in this conversation. Authorization remains software infrastructure and bounded tests only; separate explicit approval required for reference solves, six fits, reconvergence checks. No RL launch authorized.

Implementation-only handoff complete; no launch authorization recorded and no experimental output directory created. Added state_pretrain module, exact task76 config, separately approval-gated references/fit/assess/flow CLI, report tooling, strict state actor-only export/TOML loading and readiness record docs/task-76-readiness.md. Centre-membership/full-width near weighting frozen; .01 scaled-input ambiguity pairs plus exact-conflict bound; deterministic earlier-update then seed ties; N128 assessment blocked until hash-verified selection freeze. Proposed budgets: 2 new references, 6 fits <=300000 updates, <=4 coupled checks, 600s/solve, 21600s/phase, 1 GiB task storage. Flow delivery proposal includes velocity RMSE<=0.1 U+, max<=0.5 U+ and existing convergence/coefficient gates; these await launch approval, not physical-validation claims.
Verification: 377 tests passed in 45.94s; runs/task-76/development/regressions-v2.log and retained v2 fixtures. Baseline 76 passed before edits. Existing CUDA driver warning only on final run. Earlier missing-thread-environment invocation failed the environment guard then passed with required settings. Bounded tests include 101-update nonexperimental fixture, six untrained candidate assessments/reporting, blocked solver checks, export/TOML/fresh-state rejection/parity. Existing regressions include tiny solver/learner software fixtures, not experimental or RL launches. Approval-free CLI refused exit 2 with no experiment output; final safe inspect identity at runs/task-76/development/inspection-final-v2.json. git diff --check and compilation passed.
STOPPED before dense solves, the six experimental fits and reconvergence checks; no RL experiment launched. No qualified actor or scientific conclusion exists yet. Task remains In Progress and experimental criteria remain unchecked. Request explicit approval of docs/task-76-readiness.md launch proposal before proceeding.

Explicit experimental continuation approval received: “I approve continuation of task 76 through completion excepting for a specified pause reason”. This approves the documented launch proposal and all remaining phases within unchanged budgets, seeds, gates and stop conditions; no RL training. Each phase approval will bind its then-current input hashes before launch. Pause on stated reference/representability invalidation, unexpected failure, watchdog or storage cap; no automatic retries or protocol relaxation.

Approved reference phase completed successfully: N256 and N128 each steady_converged, no retries; retained N64 reused. Approval and exact input/source identities retained in runs/task-76/approval-references.json and pretrain-v1/references/manifest.json. N128 coefficient outcomes remain sealed. Development audit: no exact repeated-input conflict (bound 0); N256 has nearby scalar inputs at y+=11.6100 and 544.5237 separated by 0.00382208 scaled units with target difference 0.255936. This is a difficulty indicator, not an impossibility proof or the frozen exact-conflict pause condition. Six-fit phase launched once under approval-fit.json and unchanged sources/budgets. Software regression rerun completed with exit 0, stored separately in development/execution-regressions-v1.log.
<!-- SECTION:NOTES:END -->
