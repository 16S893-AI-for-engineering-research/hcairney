---
id: TASK-71
title: Diagnose actor fitting and critic update directions in two stages
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-15 02:53'
updated_date: '2026-10-15 03:14'
labels:
  - decision-needed
dependencies: []
references:
  - python/channel_rans/models.py
  - python/channel_rans/actions.py
  - python/channel_rans/experiment.py
  - python/channel_rans/learner.py
  - python/channel_rans/checkpoint.py
  - python/channel_rans/selection.py
  - python/channel_rans/exploration.py
  - docs/task-40-coordinate-only-experiment.md
type: spike
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Promoted from DRAFT-6 following user approval of a two-stage diagnostic procedure. Similar learned profiles across TASK-40 extended reward/replay variants motivated read-only inspection: zero-bias, positive-coordinate ReLU actors remained nearly linear with inactive first-layer units; log1p(y_plus) tanh actors often plateaued; some runs passed through similar best profiles before clipping-related collapse.

Stage 1 tests direct learning of a prescribed Van Driest coefficient curve without a critic or flow solver. Stage 2 uses a small, separate coordinate-only flow-training pilot to check whether contemporaneous critic-guided actor updates actually improve the matching reconverged objective. The stages are sequential: use direct-fit evidence to select an actor setup before interpreting critic-direction checks. Direct fitting is a diagnosis, not pretraining to be silently carried into flow training, proof of universal representational capacity, or physical validation of Van Driest against the NASA velocity target.

Scope and authorization: the current user request authorizes this Backlog task and its plan only; no implementation, configuration edits, training, flow solves, or changes to existing artifacts are authorized yet. Future work must obtain implementation/launch approval and freeze remaining experimental choices before execution. Keep production defaults, existing TASK-40 outputs, and existing model/checkpoint compatibility unchanged unless separately approved. This is a coordinate-only diagnostic investigation, not the full comparison campaign. TASK-47 remains the later state-only milestone task; do not advance it or bypass its dependencies.

Agreed checkpoint approach: three fixed checkpoints at 50, 200, and 500 actor updates, plus the first substantial-clipping checkpoint and its immediate predecessor where distinct, across three matched seeds. Use the proposed threshold of at least 5% of cells with raw outputs outside [0,1], finalized in the protocol. Do not select only best checkpoints. Existing intermediate selection artifacts contain actors but not matching critics/optimizer state; never pair an earlier actor with the final critic as evidence of the historical update direction. New full diagnostic snapshots are required.

Remaining choices to freeze: exact initialization variants and input scaling; whether to include a separately controlled nonzero-head experiment; training-point weighting and near-wall reporting interval; direct-fit optimizer settings, short/long budgets, thresholds and seed identities; Stage-2 reward/replay/critic/exploration settings, training budget, perturbation sizes, noise checks and total solve/storage budget. No large reward/replay sweep is implied.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A versioned, user-approved protocol fixes all remaining variants, seeds, budgets, error thresholds, checkpoint triggers, perturbation sizes and numerical-noise criteria before experimental execution; authorization to implement and launch is explicit.
- [ ] #2 Stage 1 fits C_target(y_plus)=0.4*(1-exp(-y_plus/26)) on the selected Re550 coordinates using the existing [16,16] actor baseline, both ReLU/tanh activations and both y_over_h/log1p(y_plus) inputs, without critic, replay, exploration or flow solves. Targets and predictions use the same cell locations; endpoints and denser intermediate locations are separately assessed.
- [ ] #3 Initialization comparisons isolate hidden-layer changes while retaining the initial constant C=0.4: test ReLU bends distributed across the coordinate range and smaller tanh hidden weights against current initialization. Input centering/scaling is a separate controlled comparison; any nonzero output-head initialization is separately declared and reports its initial error and clipping. Do not confound these with output-map changes.
- [ ] #4 Each direct-fit setting has paired raw-output-MSE and applied-clipped-coefficient-MSE fits from identical initial weights, matched training points, optimizer settings and budgets across three seeds. The raw-output loss is diagnostic only and does not remove production action bounds. Short and longer budgets distinguish slow progress from persistent failure.
- [ ] #5 Stage-1 artifacts report initial/final and learning-curve coefficient errors, near-wall and whole-channel errors, dense-grid errors, layerwise gradients, inactive ReLU units, tanh saturation and raw/applied output clipping for every seed. Success thresholds prevent a nearly constant outer-channel fit from hiding a missed near-wall rise.
- [ ] #6 Stage 2 starts only after a setup satisfies the agreed direct-fit criteria across the reported seeds and its selection is documented. If none qualifies, report the failure and revise the plan rather than silently proceeding. Flow pilots retain constant initial C=0.4 unless separately approved; supervised-fit weights are not silently reused.
- [ ] #7 The small Stage-2 pilot uses three matched seed triples, fixed checkpoints at 50/200/500 actor updates, and the first agreed clipping-threshold crossing plus its immediately preceding update where distinct. Selection is predeclared, duplicate checkpoints are removed, and absent triggers, early termination and unavailable checkpoints are explicitly reported; best-policy checkpoints are supplemental only.
- [ ] #8 Every Stage-2 checkpoint preserves the matching actor, critic, optimizer state needed for the proposed Adam step, exact diagnostic batch, actor/evaluation counters, objective and sampling definitions, coordinate transforms, and relevant random states/provenance. Reload reproduces predictions and the proposed update. Existing actor-only checkpoints are not misrepresented as complete historical learner states.
- [ ] #9 With the critic and diagnostic batch fixed, copied policies at zero and positive/negative offsets along the saved actual actor-update direction are evaluated at multiple calibrated step sizes using matched physical case, forcing, controlled initial guesses and steady-convergence criteria. Diagnostics leave live training, replay and optimizer/random states unchanged and do not add records to training replay.
- [ ] #10 Stage-2 results compare the critic surrogate change with the matching reconverged training objective and separately report E_volume. They include actual raw/applied coefficient changes, actor-gradient/update sizes, clipping fractions, step sizes, numerical-noise estimates, convergence failures and separate diagnostic solve counts. Zero or numerically unresolved coefficient/objective changes, including fully clipped actors, are inconclusive rather than successful direction checks.
- [ ] #11 Focused automated tests cover target/coordinate correctness, reproducible and independent initialization/loss comparisons, gradient blocking and recovery cases, checkpoint triggering and predecessor retention, snapshot reload and batch/update parity, diagnostic isolation, objective-sign handling, zero-direction/noise outcomes, and failure/budget accounting; existing production behavior remains covered.
- [ ] #12 The final evidence distinguishes actor fitting/optimization limitations, clipping barriers, misleading critic directions, excessive step size and later training deterioration without claiming complete causal separation. Results include every planned seed/case and unresolved questions, with no claim that direct coefficient fitting validates the physical model.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 The approved protocol, remaining-decision resolutions and exact reproducible commands/configuration identities are recorded; implementation and experiment launch approvals are traceable.
- [ ] #2 Stage-1 results and the documented actor-selection gate are complete before Stage-2 execution; any failed gate is reported and not waived silently.
- [ ] #3 Both stages have reloadable artifacts and machine-readable all-seed summaries, diagnostic plots and concise interpretation, including failures, inconclusive checks and actual compute/storage/solve counts.
- [ ] #4 Focused tests and relevant regressions pass with commands/results recorded; snapshot round trips and diagnostic non-mutation checks are included. Test success is not described as scientific validation.
- [ ] #5 Production defaults, existing runs and checkpoint/model compatibility are preserved or any separately approved changes are explicitly documented; the final diff contains no unrelated work.
- [ ] #6 Acceptance criteria are verified against evidence before completion, and the handoff states limitations and recommended next decisions without silently authorizing a larger sweep or changing TASK-47.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Planning record only: the user has authorized Backlog changes, not implementation or experiments. Re-read current code and this protocol before starting future work.

1. Confirm scope and freeze the experimental protocol with the user. Inspect models.py, actions.py, experiment.py, learner.py, exploration.py, selection.py, checkpoint.py and existing diagnostic/tests. Specify seed identities, direct-fit budgets/rates/point weights and near-wall range, error gates, pilot settings, perturbation/noise criteria and solve/storage limits. Retain TASK-47 as a separate later state-only task.
2. Establish test-first fixtures for the analytic Van Driest target, coordinate transforms, constant initial output, ReLU inactivity, tanh saturation and clipping gradients. Add checks that the diagnostic loss branches start from identical, independently owned parameters and do not alter production defaults.
3. Build a separate reproducible actor-only benchmark using the existing [16,16] architecture and Re550 cell centers. Include current ReLU/tanh and both coordinate baselines. Add controlled ReLU initialization with bends spanning the input range and smaller-weight tanh initialization, retaining the zero-weight head and bias 0.4 for hidden-only comparisons. Test input centering/scaling separately. Include small nonzero head weights only as an explicitly approved separate comparison, not an implicit change to the baseline.
4. For each agreed variant and seed, run raw-output and bounded-output MSE fits from cloned initial weights with identical optimizer settings and budgets. Measure progress at the agreed short budget, roughly comparable to existing actor-update counts, and a longer budget. Save coefficients, raw outputs, errors and layer/output diagnostics; assess dense-grid and near-wall behavior rather than only average training error.
5. Review Stage-1 evidence and apply the predeclared gate. Select an initialization/scaling setup based on all-seed performance. If no setup passes, stop and investigate optimization/clipping/representation without declaring capacity failure from one optimizer run. Record the decision before any flow pilot. Do not reuse fitted Van Driest weights as flow-training initialization by default.
6. After separate pilot launch approval, configure a small fresh coordinate-only pilot with the chosen actor setup, fixed critic/reward/replay/exploration choices and three matched seed triples. Derive the evaluation budget from the agreed actor-update budget and warmup so update-count checkpoints are reached. Use new output locations and keep training and diagnostic budgets separate.
7. Add opt-in full diagnostic snapshots at actor-update counts 50, 200 and 500. Track clipping at every actor-update boundary with a bounded rolling predecessor snapshot, retaining the first >=5% raw-outside-[0,1] crossing and the immediately preceding state, subject to the frozen threshold. Deduplicate overlaps and report absent triggers/early stops. Store actor, critic, optimizer state, batch, counters, transforms, objective/sampling metadata and random-state/provenance needed for faithful reconstruction. Verify reload parity.
8. On independently owned copies at each selected checkpoint, freeze the critic and exact batch, calculate the actual proposed Adam parameter displacement using saved optimizer state, and retain the unmodified base. Distinguish this displacement from the bare loss gradient; save both norms and the resulting coefficient change. Never update live training state or pair actors and critics from different times.
9. Evaluate base and positive/negative scaled offsets along that same saved displacement at multiple predeclared/calibrated sizes. Use matched steady solves, the same physical case/forcing and controlled initial guesses, with convergence/noise checks. Keep these solves out of replay; count attempts, failures and any calibration work against the diagnostic budget with no hidden retries.
10. Compare frozen-critic surrogate predictions and matching measured objective changes, with E_volume reported separately. Record clipping, actual coefficient changes and all seed/checkpoint/step-size outcomes. Treat zero directions, fully clipped/no-change fields and differences below the numerical resolution as inconclusive. Use smaller-step behavior to distinguish a bad direction from an excessive full update.
11. Run focused tests and relevant regressions, including complete snapshot/batch/update replay, trigger/predecessor behavior, deterministic non-mutation of live training/RNG/replay and failure accounting. Produce reproducible all-seed summaries and plots for both stages, preserving existing run artifacts and compatibility.
12. Review evidence against every acceptance criterion and Definition of Done item using the task-finalization workflow before marking complete. Report what is supported, what remains unresolved, and proposed next decisions; do not change production defaults, launch broader sweeps or advance TASK-47 without separate approval.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning only: promoted DRAFT-6 and expanded it to the user-approved sequential two-stage procedure. No source/configuration changes, implementations, training or diagnostic solves have been performed. Fixed checkpoint counts are agreed; remaining numeric choices and execution approvals are explicit protocol gates.
<!-- SECTION:NOTES:END -->
