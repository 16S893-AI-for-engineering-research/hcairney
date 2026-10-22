---
id: TASK-90
title: >-
  Pretrain ensemble Van Driest actors and assess coupled-solver robustness in
  two reviewed stages
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-22 20:44'
updated_date: '2026-10-22 21:12'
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
- [ ] #1 Stage 1 data: all 96 frozen training fields and converged analytic Van Driest reference states have verified mesh/physics/field identities; production stencil inputs and cell-centre coefficient targets are retained. Only training-ensemble data are loaded; final-test fields/results and confirmation-pilot outcomes are excluded.
- [ ] #2 Stage 1 split/scaling: a saved seeded whole-case 72/24 split is identical for all fits; min/max normalization is derived only from the 72 fitting cases, shared across stencil positions and fits, then frozen without clipping or adaptive normalization. Degenerate/nonfinite scaling data are rejected explicitly; validation excursions are reported.
- [ ] #3 Stage 1 fitting: exactly six architecture/activation configurations times three declared shared seeds use the historical initialization procedure and frozen inherited Adam/cadence/patience/ceiling settings. Full-batch fitting loss weights cases equally and cells by normalized width, with no old near-wall loss term or duplicate weighting.
- [ ] #4 Stage 1 selection: checkpoint selection and patience use equally case-weighted, volume-weighted validation coefficient MSE; retain every new best with deterministic earlier-update ties, separate best tracking from meaningful-improvement patience, and record initial/every-cadence/final metrics. Select one best checkpoint per completed fit regardless of quality; failures retain explicit status and all attempts, without hidden retries or substitutions.
- [ ] #5 Stage 1 exports/report: all 18 fit records retain curves, stopping reasons, selected updates, raw/applied coefficient errors and ranges, spatial errors, worst-case errors and fitting/validation comparisons by architecture and seed. Actor-only exports include architecture, weights, bounds, exact stencil/feature/scaling metadata and provenance; reload reproduces predictions and incompatible artifacts fail clearly.
- [ ] #6 Stage boundary: stage 1 is independently runnable and produces a reviewable report without implementing stage-2 coupled-assessment tooling. After stage-1 execution, work stops for explicit user review/approval before stage-2 implementation; each experimental stage requires separately recorded launch approval and fixed budgets. Fitting quality does not gate stage-2 eligibility.
- [ ] #7 Stage 2 execution: an independently runnable script consumes frozen stage-1 exports and attempts all 18 actors across all 96 cases under approved controls, with an independent standard unforced-baseline reset and no actor updates. Any unavailable/invalid actor is explicitly accounted for rather than substituted; fitting/validation membership and matching analytic references are preserved.
- [ ] #8 Stage 2 outcomes: report each case convergence/status, retries, work/cost, velocity and coefficient discrepancies versus matching analytic Van Driest references, coefficient saturation and solver-time feature-range excursions. Present fitting and validation subsets separately and together, including worst cases, failures and actor/seed variation; do not invent post-hoc accuracy gates or treat fitting success as solver robustness.
- [ ] #9 Stage 2 failure/selection integrity: retain failed attempts without redraws, case omission or retries beyond the frozen solver procedure. Failed/incomplete sets have no accepted complete-ensemble score; any successful-case summaries are explicitly conditional. Solver outcomes cannot change frozen stage-1 checkpoint selection or silently initiate additional training.
- [ ] #10 Both stages: focused tests cover split/scaling isolation, equal-case/volume loss, deterministic selection/patience, export/reload compatibility and stage boundaries; stage-2 tests additionally cover baseline resets, fixed-actor execution, budgets, failure accounting and report separation. Historical defaults/artifacts and independent final-test isolation remain intact.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Stage 1: retain exact commands/configurations, software/source/data hashes, reference convergence evidence, split case IDs/seed, three initialization seeds/procedure, normalization extrema, optimizer/stopping settings and approved compute/storage limits in a task-specific location.
- [ ] #2 Stage 1: preserve all fit attempts, learning curves, checkpoints/exports, metric tables and spatial-error plots; document script usage and independently verify selected-checkpoint metrics and reload parity. Record bounded software tests separately from experimental fits/reference work.
- [ ] #3 Stage 1 review stop: publish architecture/seed comparisons and limitations, account for all 18 fits and resource use, and record user review before any stage-2 implementation. Do not label actors solver-qualified or RL-ready from supervised fitting alone.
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
<!-- SECTION:PLAN:END -->
