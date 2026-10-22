---
id: TASK-90
title: >-
  Pretrain ensemble Van Driest actors and assess coupled-solver robustness in
  two reviewed stages
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-22 20:44'
updated_date: '2026-10-22 23:49'
labels: []
milestone: m-8
dependencies:
  - TASK-53
references:
  - TASK-76
  - TASK-78
  - TASK-54
documentation:
  - docs/task-53-forcing-freeze.md
  - docs/task-53-forcing-freeze.json
type: task
ordinal: 53500
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide known-reference actors for solver-robustness investigations before TASK-54, separating coefficient fitting from coupled-solver behavior. Use the frozen TASK-53 training ensemble and the analytic Van Driest closure; do not train against the physical target velocity. A small architecture study tests capacity and activation effects across manufactured state variation without claiming physical validation or unique coefficient identification.

Agreed delivery boundary: implement only stage 1 first, obtain launch approval, run pretraining and publish its report, then STOP for user review. Stage 2 implementation must wait for explicit approval after that review; stage 2 experimental launch also requires approval. This task creation authorizes specification only: no source edits, reference solves, fits, coupled solves or RL launches yet.

Stage 1 studies two-hidden-layer widths [8,8], [12,12], [16,16], each with tanh and ReLU, using three shared initialization seeds (18 fits). Reuse the previous pretraining initialization procedure, Adam settings, evaluation cadence, patience and update ceiling, adapting checkpoint selection/patience to validation loss. Use the current state-only actor stencil and production feature reconstruction, log1p(abs(U_y)*y^2/nu), coefficient-output convention and bounds [0,1]; target C(y+)=0.4*(1-exp(-y+/26)).

Use converged analytic-Van-Driest states for the exact 96 TASK-53 training forcing cases. Fix a reproducible whole-case 72 fitting / 24 validation split shared across all fits. Full-batch loss is the mean across cases of cell-width-normalized squared coefficient error; no extra near-wall regional weighting and no double weighting through sampling. Compute one min/max over transformed features in the 72 fitting cases, shared across stencil positions, and freeze z=2*(chi-min)/(max-min)-1. Do not fit scaling on validation, adapt it per case/iteration, or clip excursions. Reserve exact split/initialization seeds, source identities, commands and budgets before launch.

Stage 2 separately assesses all 18 selected actors on all 96 training-ensemble cases (1728 actor-driven solves), with a frozen actor and independent reset to the standard unforced C=kappa baseline for each case. Use existing RL convergence tolerances and finite solver work limits, reconciled explicitly with TASK-53 numerical settings before launch. Compare with corresponding analytic Van Driest forced references. No coefficient-fitting quality gate excludes actors from stage 2; invalid/incompatible artifacts are rejected. Solver outcomes cannot retrospectively reselect checkpoints or trigger undisclosed extra fits. Poor fits or nonconvergence are valid reported investigation outcomes, not automatic task failure.

Scope boundaries: no final-test ensemble access (including reference outcomes), independent confirmation-pilot tuning, RL training, replay/ensemble-learning implementation, silent case replacement or changes to historical artifacts/defaults. Fitting/validation subsets here are subdivisions of the training ensemble, not the independent final test. This task supplies diagnostic/reference actors for TASK-54, not automatic RL-ready initialization or proof of aggregation correctness.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Stage 1 data: all 96 frozen training fields and converged analytic Van Driest reference states have verified mesh/physics/field identities; production stencil inputs and cell-centre coefficient targets are retained. Only training-ensemble data are loaded; final-test fields/results and confirmation-pilot outcomes are excluded.
- [x] #2 Stage 1 split/scaling: a saved seeded whole-case 72/24 split is identical for all fits; min/max normalization is derived only from the 72 fitting cases, shared across stencil positions and fits, then frozen without clipping or adaptive normalization. Degenerate/nonfinite scaling data are rejected explicitly; validation excursions are reported.
- [x] #3 Stage 1 fitting: exactly six architecture/activation configurations times three declared shared seeds use the historical initialization procedure and frozen inherited Adam/cadence/patience/ceiling settings. Full-batch fitting loss weights cases equally and cells by normalized width, with no old near-wall loss term or duplicate weighting.
- [x] #4 Stage 1 selection: checkpoint selection and patience use equally case-weighted, volume-weighted validation coefficient MSE; retain every new best with deterministic earlier-update ties, separate best tracking from meaningful-improvement patience, and record initial/every-cadence/final metrics. Select one best checkpoint per completed fit regardless of quality; failures retain explicit status and all attempts, without hidden retries or substitutions.
- [x] #5 Stage 1 exports/report: all 18 fit records retain curves, stopping reasons, selected updates, raw/applied coefficient errors and ranges, spatial errors, worst-case errors and fitting/validation comparisons by architecture and seed. Actor-only exports include architecture, weights, bounds, exact stencil/feature/scaling metadata and provenance; reload reproduces predictions and incompatible artifacts fail clearly.
- [x] #6 Stage boundary: stage 1 is independently runnable and produces a reviewable report without implementing stage-2 coupled-assessment tooling. After stage-1 execution, work stops for explicit user review/approval before stage-2 implementation; each experimental stage requires separately recorded launch approval and fixed budgets. Fitting quality does not gate stage-2 eligibility.
- [ ] #7 Stage 2 execution: an independently runnable script consumes frozen stage-1 exports and attempts all 18 actors across all 96 cases under approved controls, with an independent standard unforced-baseline reset and no actor updates. Any unavailable/invalid actor is explicitly accounted for rather than substituted; fitting/validation membership and matching analytic references are preserved.
- [ ] #8 Stage 2 outcomes: report each case convergence/status, retries, work/cost, velocity and coefficient discrepancies versus matching analytic Van Driest references, coefficient saturation and solver-time feature-range excursions. Present fitting and validation subsets separately and together, including worst cases, failures and actor/seed variation; do not invent post-hoc accuracy gates or treat fitting success as solver robustness.
- [ ] #9 Stage 2 failure/selection integrity: retain failed attempts without redraws, case omission or retries beyond the frozen solver procedure. Failed/incomplete sets have no accepted complete-ensemble score; any successful-case summaries are explicitly conditional. Solver outcomes cannot change frozen stage-1 checkpoint selection or silently initiate additional training.
- [ ] #10 Both stages: focused tests cover split/scaling isolation, equal-case/volume loss, deterministic selection/patience, export/reload compatibility and stage boundaries; stage-2 tests additionally cover baseline resets, fixed-actor execution, budgets, failure accounting and report separation. Historical defaults/artifacts and independent final-test isolation remain intact.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Stage 1: retain exact commands/configurations, software/source/data hashes, reference convergence evidence, split case IDs/seed, three initialization seeds/procedure, normalization extrema, optimizer/stopping settings and approved compute/storage limits in a task-specific location.
- [x] #2 Stage 1: preserve all fit attempts, learning curves, checkpoints/exports, metric tables and spatial-error plots; document script usage and independently verify selected-checkpoint metrics and reload parity. Record bounded software tests separately from experimental fits/reference work.
- [x] #3 Stage 1 review stop: publish architecture/seed comparisons and limitations, account for all 18 fits and resource use, and record user review before any stage-2 implementation. Do not label actors solver-qualified or RL-ready from supervised fitting alone.
- [ ] #4 Stage 2: before launch record review/implementation approval, launch approval, exact actor/reference identities, initial profile, reconciled RL/TASK-53 numerical controls, commands, 1728-solve accounting and compute/storage limits.
- [ ] #5 Stage 2: retain per-case requests/results, convergence/work/failure evidence, comparisons and a reproducible report, separately identifying fitting/validation cases and unavailable actors. Verify preserved stage-1 selection/export identities and record stage-2 software tests and experimental resource use.
- [ ] #6 Final handoff: provide both script instructions and reports, diagnostic actor locations and evidence-backed robustness limitations for TASK-54; distinguish coefficient fit, coupled-solver outcomes and physical validity. No RL launch or final-test inspection occurs; task completion does not require all actors to fit well or converge.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Stage 1 implementation only, authorized by the current user request; no experimental launch.
1. Reuse the 96 retained converged analytic training references, verifying frozen training fields, mesh/physics, coefficient source, saved forcing and convergence evidence; never open confirmation/final-test data.
2. Add task-specific seeded 72/24 split and shared fitting-only min/max scaling supported by production observation reconstruction without altering historical defaults.
3. Implement 18 independent full-batch fits with inherited initialization/Adam/cadence/patience/ceiling, validation-MSE-only selection, strict tie handling, exports and independent reload checks.
4. Add exclusive-output, identity-bound launch approval, finite time/storage/update budgets, failure accounting and stage-1 report generation. No stage-2 implementation.
5. Verify with bounded synthetic software tests and read-only readiness inspection; document exact user launch commands. Leave task In Progress pending user-run experiments and later review.

6. User-approved patience correction: keep validation-MSE checkpoint ranking, but reset the separate 5000-update patience reference only for a validation-RMSE drop of at least 1e-6; add regression tests, label metric units in configuration/curves/docs, and regenerate the read-only launch identity. Do not launch experiments or alter budgets.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Stage-1 implementation authorized by the current user request; user explicitly retained pretraining launch. Implemented scripts/run_task90_pretrain.py and scripts/report_task90_pretrain.py, task-specific ensemble fitting/data/scaling modules, frozen configs/task90-stage1-v1.json, docs/task-90-stage1.md, and focused tests. Historical defaults/exports remain unchanged; production ActorCoordinates has an explicit opt-in ensemble-scaling contract. No stage-2 assessment tooling was implemented.
Reuses the 96 retained analytic training responses with frozen field/mesh/physics/source checks, transport-RHS linkage, coefficient and convergence checks. No new reference solves are required or authorized. Only the training ensemble is loaded; the standard forcing loader verifies its inverse-design arrays, but inverse/physical target velocities are never used for fitting or selection. No confirmation/final-test paths were opened.
Reserved split seed 9000072; 72 fitting / 24 validation; initialization seeds 7600111, 7600121, 7600131 shared across widths 8/12/16 and tanh/ReLU. Inherited Adam lr=1e-4, betas=(0.9,0.999), eps=1e-8, no decay/clipping/dropout; cadence=100, patience=5000, ceiling=50000. Selection uses raw volume/equal-case validation MSE only, strict earlier-update ties and separate 1e-6 meaningful-improvement patience. Every strict best is retained; no quality gate or cross-seed exclusion. Actor-only exports have strict compatibility and independent metric/reload checks.
Launch requires explicit --approve-stage1 identity, exclusive output runs/task-90/stage1-v1 and fixed limits: 18 single attempts / 900000 updates / 86400 worker seconds / 2147483648 bytes / zero new reference or coupled solves / zero retries. Reports account for all expected fits, including unavailable/failed fits, and stop for user review.
Verification: baseline tests had 41 passed / 5 skipped. Expanded bounded software checks: 307 passed / 129 skipped / one existing Torch old-CUDA-driver warning in 156.41 seconds (the initial expanded invocation hit the 120-second shell timeout; rerun with sufficient test timeout completed). Command: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_ensemble_pretrain.py tests/python/test_actor_pretrain.py tests/python/test_stencil_pretrain.py tests/python/test_state_pretrain.py tests/python/test_state_features.py tests/python/test_experiment.py tests/python/test_models.py tests/python/test_state_scaling.py tests/python/test_state_scaling_paths.py tests/python/test_input_scaling.py tests/python/test_critic_stencil.py tests/python/test_checkpoint.py -q. New tests use tiny synthetic data and at most two Adam updates, never retained-ensemble fits; cover data linkage/convergence rejection, split/scaling isolation, weighted loss, selection/patience, exports, report recomputation, failure retention and identity-bound approval. git diff --check passes.
Read-only readiness inspection verified all 96 training references and produced docs/task-90-stage1-readiness.json. Fitting transformed extrema: [0.012242003272937157, 8.139578790242483]; validation scaled range [-0.9173976911698809, 0.8755223761297053], no excursions. Inspection identity SHA-256: 596385832348f539e06754ddd1a78fbca577f7efbd9773f33bf3bf83f0956d53. Output does not exist. No retained experimental fit/reference/coupled/RL work was launched. Stage-1 launch, experimental acceptance/DoD evidence, stage-1 user review and all stage-2 work remain pending; leave task In Progress and acceptance criteria unchecked.

User-approved correction before launch: keep validation raw coefficient MSE for strict-best checkpoint selection, but reset patience when sqrt(reference_mse)-sqrt(current_mse) >= 1e-6. This explicitly clarifies AC #4: patience derives RMSE from the same equally-case/volume-weighted validation MSE, preserving the historical absolute tolerance units rather than applying 1e-6 directly to MSE. The stored reference_score remains MSE; curve fields now explicitly label patience_reference_mse and patience_reference_rmse. Configuration declares meaningful_improvement_metric=validation-raw-coefficient-RMSE; docs/generated report describe the rule. Patience length (5000), cadence, update ceiling, proposed time/storage budgets and all historical pretraining modules are unchanged.
Added regression tests for cumulative sub-threshold improvements at small MSE, exact RMSE threshold, zero loss, worsening, strict-best/tie independence and labeled curve references. Confirmed both new patience tests failed against the old implementation, then passed after the correction. Focused regressions: 79 passed, 12 skipped, one existing Torch CUDA-driver warning using test_ensemble_pretrain.py, test_actor_pretrain.py, test_stencil_pretrain.py and test_state_pretrain.py. git diff --check passes.
Regenerated docs/task-90-stage1-readiness.json via read-only --inspect: 96 references verified; output still absent. New identity SHA-256: 3fd458157a4bd54f0b71ff69a1870827ee80455750a76901827cc4f763b1c3bf. Previous launch hash is obsolete. No experimental fitting or reference/coupled/RL solves launched. Task remains In Progress pending user-run stage 1 and later review.

Stage 1 completed and reviewed by the user: user reports running the approved pretraining script, considers results good, and authorizes closing stage-1 items only. Independent read-only review agrees. Evidence: runs/task-90/stage1-v1/report/report.md, report/verification.json, summary.json, invocation.json, manifest.json, selection-freeze.json, split-scaling.json and all 18 fit folders. Launch approval is bound to identity 3fd458157a4bd54f0b71ff69a1870827ee80455750a76901827cc4f763b1c3bf; current read-only inspection reproduced it exactly. Verified archived source/input hashes, all 96 training reference identities/convergence records, saved production features/data, seeded 72/24 split and fitting-only scaling. No validation scaling excursions. No new reference, coupled or RL solves were launched during review.
All 18 declared fits completed in single attempts; zero failures/retries/substitutions. Independently reloaded all selected checkpoints and actor exports and reproduced fitting/validation raw/applied metrics and spatial predictions. Replayed every saved curve to verify strict-best selection, earlier-update ties, retained best checkpoints, RMSE meaningful-improvement patience and stopping. Four fits reached the 50000-update ceiling; fourteen stopped on patience. All selected exports remain eligible for later assessment, without a fitting-quality gate. Resource use: 601000/900000 updates, 2523.7978986557573/86400 worker seconds (about 42.1 minutes), 120824092/2147483648 retained bytes at review.
Architecture/seed comparison: mean validation coefficient MSE for widths 8/12/16 is respectively 9.24755e-5/4.09033e-5/1.13851e-4 for tanh and 2.27268e-5/2.31166e-5/2.00560e-5 for ReLU. ReLU is better on average here, but seed variation is substantial and increasing width is not uniformly beneficial. Individual validation MSE spans 1.75642e-6 to 2.24713e-4. These are coefficient-fitting results only, not solver qualification, physical validation or RL readiness.
Fresh bounded software verification: PYTHONDONTWRITEBYTECODE=1 OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest -p no:cacheprovider tests/python/test_ensemble_pretrain.py tests/python/test_actor_pretrain.py tests/python/test_stencil_pretrain.py tests/python/test_state_pretrain.py -q: 79 passed, 12 skipped in 17.37 seconds; one existing old-CUDA-driver warning. Read-only artifact verification passed without regenerating or modifying run reports.
Closed stage-1 AC #1-6 and DoD #1-3. AC #10 has verified stage-1 coverage but remains unchecked because its stage-2 requirements are pending. Stage-2 AC #7-9, DoD #4-5 and final handoff DoD #6 remain open. Task remains In Progress. User review is recorded, but this request explicitly authorizes no other edits: stage-2 implementation is NOT approved, and its experimental launch also still requires separate approval. Only the Backlog task was updated; no source, configuration, documentation or experimental artifacts were edited.
<!-- SECTION:NOTES:END -->
