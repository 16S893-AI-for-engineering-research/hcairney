---
id: TASK-53.3
title: Support velocity-inversion candidates in the forcing sweep
status: Done
assignee:
  - '@openai'
created_date: '2026-10-22 16:10'
updated_date: '2026-10-22 16:26'
labels: []
milestone: m-8
dependencies:
  - TASK-53.1
  - TASK-53.2
references:
  - scripts/sweep_forcing.py
  - python/channel_rans/forcing_pilot.py
  - python/channel_rans/velocity_design.py
  - python/channel_rans/velocity_forcing.py
  - configs/velocity-design-example.toml
  - docs/forcing-pilot.md
  - docs/velocity-design.md
parent_task_id: TASK-53
type: feature
ordinal: 90000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Task 53 needs comparable evidence across forcing families before production settings can be selected. TASK-53.2 supplies bounded reference-velocity design and inverse forcing construction, while the existing forcing sweep supplies frozen-source solves and LES comparison reports. Connect these tools so the user can systematically explore explicitly named ensembles through one sweep command instead of manually advancing and importing each design.

User-approved workflow: invoking the forcing sweep with a referenced velocity-design config authorizes stages 1 and 2 within that sweep. No approval JSON, extra approval flag or intermediate review gate is required there; the separate stage-3 confirmation campaign must not run. Standalone stage commands retain their current approval requirements. This is a software integration task only: no targeted exploratory campaigns, family selection, production or held-out freezing, training/replay integration or physical-validation claims. Configurable evaluation Van Driest parameters are deferred; existing fixed evaluation remains kappa=0.4 and A_plus=26. This task creation authorizes specification only, not source edits or solves.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The existing scripts/sweep_forcing.py command accepts explicit named velocity-inversion candidates referencing a velocity-design TOML such as configs/velocity-design-example.toml. Existing Fourier generation, saved-field reuse and legacy sweep configurations remain supported; no automatic Cartesian grid or general plugin framework is introduced.
- [x] #2 A velocity-inversion candidate uses the existing TASK-53.2 stage-1 design and stage-2 forcing machinery, saving the targets and calculating exactly one field per saved target in the same identity/order. Sweep execution requires no stage approvals, approval files or additional authorization flag, and never invokes the stage-3 confirmation campaign. Standalone approval-gated commands remain unchanged.
- [x] #3 Each referenced design config owns its case/reference mesh, reference Van Driest closure, epsilon, maximum mode, positive count and dedicated seed. The sweep owns evaluation setup/source, LES inputs, prefix counts, tighter checks and finite evaluation budgets. Inverse seeds need not equal the sweep seed; the sweep seed remains required when Fourier generation needs it, while inverse-only configurations need not provide an unused sweep seed.
- [x] #4 Every candidate provides exactly the largest requested prefix count. Prefixes use the first prescribed saved fields; no silent truncation, extra generation or replacement occurs. design_config resolves relative to the sweep TOML, and paths inside the design TOML resolve relative to that design TOML.
- [x] #5 All referenced configurations and mesh/physics/count/source compatibility are validated before any solve. Conflicting settings and unsupported inputs fail clearly rather than being silently overridden. Source identity and strict output-no-overwrite behavior remain enforced; generated artifacts and completed attempts are retained when later work fails.
- [x] #6 Construction uses the design reference closure and actual discrete transport. Evaluation independently uses the sweep-selected fixed Van Driest source or frozen learned actor. Mesh/physics incompatibility is rejected; different reference closure parameters are explicitly identified as cross-closure evaluation rather than target recovery. No new configurable evaluation parameters or initializer changes are introduced.
- [x] #7 The exact saved inverse forcing arrays feed the existing ordinary and optional tighter pilot solves without redraw, projection, mean subtraction, amplitude normalization, clipping or field modification. The inverse artifact retains its distinct schema and is not mislabeled as Fourier coefficients. Each solve independently resets from the same sweep initializer and retains finite work limits.
- [x] #8 Inverse candidates receive the existing complete-only means/spread, prefix stability, ordinary/tighter differences, convergence/retries/work, signed-stress and applicable learned-input/action reports, plus separate-half LES plots using both agreed response definitions and a fixed evaluation-source unforced velocity denominator. Failed prescribed members remain visible without replacement or accepted incomplete ensemble statistics.
- [x] #9 Outputs retain submitted and resolved sweep/design configurations, relevant input snapshots, reference closure, targets, ordered forcing fields, per-field and artifact hashes, RNG provenance and all solve attempts. Reports distinguish the reference-only velocity bound from measured evaluation responses; target profiles are not training targets, and no LES-fit acceptance threshold or physical-validation claim is introduced.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests cover mixed and inverse-only configuration, relative paths, seed/count ownership, preflight rejection, stage-1-to-stage-2 saved-array/order consumption, no approval or confirmation calls, artifact identity/corruption, unchanged evaluation fields, independent resets, failure retention and existing report/LES behavior. Relevant existing Fourier, inverse-design and pilot regressions pass.
- [x] #2 Document the single-command workflow, provide an illustrative sweep TOML referencing velocity-design configuration, explain parameter ownership and reference/evaluation closure distinction, and clearly distinguish automatic sweep execution from unchanged standalone review gates. Example settings are not production choices.
- [x] #3 Record test commands, results and limitations. Run only bounded software-verification checks needed for integration; do not launch targeted exploratory sweeps, tune settings, generate sealed final-test ensembles or alter retained historical runs.
- [x] #4 Verify the task against retained software evidence and leave parent TASK-53 open for targeted pilots, second-seed evidence, production decisions, D16 updates and training/final-test field freezing.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add strict named velocity-inversion candidates with design-relative paths, independent seeds, exact counts, and preflight mesh/physics/mode checks. Preserve Fourier and legacy inputs.
2. Share the existing saved-target transport calculation through a sweep-only entry point, without fabricated approvals; retain standalone gates. Save and reload distinct design/inverse artifacts before evaluation.
3. Feed unchanged ordered arrays into existing pilot evaluation/reporting, retain source/configuration identities and failed attempts, and explicitly label reference-only bounds and cross-closure evaluation.
4. Add focused configuration, integrity, failure-retention and bounded native integration tests; document the workflow and illustrative configuration. Run relevant regressions only, record evidence, and leave TASK-53 open.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented strict named velocity_inversion candidates, independent design seed/count ownership and preflight validation; shared saved-target inverse transport without human-approval fabrication or stage-3 calls. Saved design/inverse artifacts are retained before baseline work and exact reloaded fields feed existing pilot reports. Standalone approved outputs and approval-gated CLI behavior are preserved.
Baseline before changes: 149 focused tests passed. Final regression command (single-threaded channel-rans-dev Python): python -m pytest tests/python/test_forcing_pilot_inverse.py tests/python/test_forcing_pilot.py tests/python/test_forcing_pilot_sources.py tests/python/test_forcing.py tests/python/test_velocity_design.py tests/python/test_velocity_forcing.py tests/python/test_velocity_confirmation.py tests/python/test_forced_solver.py tests/python/test_selection.py tests/python/test_state_features.py -q --require-retained-inputs. Result: 280 passed, one existing PyTorch CUDA-driver warning, 25.65 s. git diff --check passed.
Added 27 inverse integration checks, including one real four-cell mixed sweep (two baselines and two prescribed fields) confined to pytest temporary output. All design/transport checks use actual native computations; orchestration/failure tests use explicit substitute evaluation responses. Illustrative config preflight passed for count=12, dedicated design seed=532, with no advancement. No exploratory campaign, tuning, production/held-out freezing, training integration or historical-run edits. TASK-53 remains open.

Final rerun after preserving original lazy Fourier generation behavior: same recorded regression command => 280 passed, one existing CUDA-driver warning, 24.90 s; git diff --check passed. Evidence mapping: new inverse tests plus legacy Fourier/source regressions verify AC1/3/4/5; saved-order/no-approval/no-confirmation, artifact corruption and standalone forcing/confirmation regressions verify AC2/7/9; real native mixed test and cross-closure/report-routing tests verify AC6; complete/failure response tests and existing pilot/source/selection regressions verify AC8, independent resets, work and applicable learned diagnostics. Documentation and example inspected, and the example passed configuration-only preflight. Parent TASK-53 was re-read and remains In Progress with Stage-2 criteria unchecked.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented named velocity-inversion candidates in the existing forcing sweep, with strict design-relative configuration, independent seeds, exact counts, saved-target inverse construction and unchanged saved-field evaluation. Standalone approvals remain required; sweep authorization is distinct and never invokes confirmation. Added retained artifacts, closure/bound provenance, 27 focused integration cases, documentation and an illustrative TOML. Verified by 280 passing regressions (one existing CUDA-driver warning), bounded native four-cell wiring and example preflight; git diff --check passed. No targeted campaigns, production decisions, training/final-test freezing or historical-run edits. Parent TASK-53 remains open.
<!-- SECTION:FINAL_SUMMARY:END -->
