---
id: TASK-46
title: Store equilibrium state-only records and three critic contexts
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-15 00:51'
labels:
  - implementation
milestone: m-7
dependencies:
  - TASK-45
  - TASK-33
references:
  - implementation_guide.md
ordinal: 46000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 6.4–6.5; 6.7; DECISIONS.md D8/D13/D18; docs/training-toml.md.

Purpose: connect the existing frozen flow-dependent actor and qualified implicit callback to unforced state-only training, collecting trustworthy final-equilibrium observations/actions and supporting three independently selectable critic contexts. This includes training TOML configuration and collection/performance-check wiring, not storage alone. Final local records are an intentional approximation: they are not numerical-iteration transitions or exact sensitivities through the coupled solver.

User-approved configuration: extend the existing simplified TOML v1 interface and existing training commands. Add actor.mode with coordinate_only as the omitted-field default; state_only fixes actor input to chi with log1p preprocessing. Omitted actor.features resolves to [chi] in state-only mode; if supplied it must be exactly [chi]. State-only runs must explicitly supply critic.features, choosing [chi], [y_plus], [y_over_h], [chi, y_plus], or [chi, y_over_h]. C remains a separate action input. Preserve existing coordinate-only configurations, including critics using both coordinates. Actor and critic feature definitions remain independent.

User-approved transforms: critic chi uses the same authoritative reconstruction and log1p(chi) transform as the actor, without additional scaling, running normalization or clipping. Critic y_plus retains log1p; y_over_h retains identity. Critic coordinate representation is configurable rather than hard-coded to y/h. The coordinate-only experiment results can inform its later selection.

Numerical handoff: state_only selects a named, versioned protocol containing TASK-45's separately approved case-limited controls and finite budgets, with the matching saved unforced C=kappa initial velocity. Coordinate-only runs retain their existing protocol. Keep ordinary TOML simple rather than exposing every callback numerical control; show the resolved protocol, controls, initialization and input hashes in inspection and retained resolved configuration. Approval is a starting protocol, not a learned-policy convergence guarantee. Preserve all historical TASK-45 evidence and pause-on-failure rules.

Scope boundary: implement configuration support without freezing the scientific comparison. TASK-48 owns coordinate-representation selection, final learning/exploration settings, seeds, study budgets, accuracy thresholds and evaluation cadence. Three critic formulations still give 18 configurations per seed when one coordinate representation is selected consistently; comparing both would require an explicit study expansion. TASK-47 owns reconverged update-direction diagnostics; forced-ensemble collection and realization sampling extensions remain TASK-54/55. No new design review is required for the choices approved here; material departures require user review.

Current authorization: task update and implementation planning only. Leave TASK-46 To Do; no implementation, source/document changes or study runs are authorized by this update. Software/numerical verification is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Existing TOML v1 and the existing training CLI support actor.mode = state_only; omitted mode preserves coordinate_only behavior. State-only actor.features is generated as [chi] when omitted and must be exactly [chi] when supplied. Unknown modes, forbidden actor inputs and malformed configuration fail before solves or run output.
- [x] #2 State-only runs require explicit critic.features and accept the five approved lists: [chi], [y_plus], [y_over_h], [chi, y_plus], [chi, y_over_h]. Versioned critic definitions distinguish state, coordinate and combined contexts, preserve explicit column ordering and retain log1p(chi), log1p(y_plus) and identity(y_over_h). Existing coordinate-only feature combinations remain supported unchanged; C is separate and targets/errors/full post-solve velocity profiles are excluded from inference inputs.
- [x] #3 State-only configuration resolves to a named, versioned TASK-45-approved numerical protocol and matching saved C=kappa initialization without altering coordinate-only protocol meaning. Dry-run, inspect-json and saved resolved configuration expose actor/critic definitions, protocol identity, numerical limits, initialization identity and checked input hashes; inspection performs no solves, random draws, model construction or run-output creation.
- [x] #4 Unforced training collection and unperturbed performance/checkpoint-selection evaluations use the frozen flow-dependent callback, preserving TASK-44 final consistency and TASK-45 explicit controls/budgets. Successful records recompute final actor observations from accepted velocity using the authoritative builder; recomputed behavior physical C exactly matches the accepted solver coefficient field. Initial guesses and intermediate iterations are not equilibrium learning rows.
- [x] #5 Each successful cell record retains geometry, actor/critic observations, raw and executed behavior actions, base-snapshot action on the identical final behavior-flow observation, terminal return and evaluation/realization provenance. Validation rebuilds declared final-state features from accepted velocity; base/behavior comparisons do not substitute a separately reconverged base flow.
- [x] #6 Only complete successful equilibria enter evaluation-balanced replay. Failed/interrupted or budget-exhausted solves consume the applicable attempt budget, preserve configured diagnostics, pause training/selection and cause no replay admission, update, policy promotion or automatic recovery. Equal-cell/volume sampling and local/global reward weighting remain independent with no double volume weighting.
- [x] #7 State-only model/experiment/replay and record compatibility are explicit and tested: coordinate-only weights/replay cannot be silently loaded or resumed, incompatible critic definitions cannot mix, and actor updates hold stored actor/critic observations fixed without differentiating through the solver. Checkpoint resume rejects changed actor mode, critic context/transforms or numerical protocol.
- [x] #8 The existing full and checkpoint_only evidence modes, output controls, learner schedules, reward settings, selection by E_volume and checkpoint controls work with state-only collection. Focused runnable integration examples exercise successful collection/replay/update for all five critic feature choices without claiming calibration or freezing the TASK-48 study.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests cover approved TOML choices/defaults, invalid inputs, feature ordering/transforms and leakage prevention, accepted-equilibrium action equality, same-observation base/behavior comparison, fixed-observation updates, failure exclusion and compatibility/restart rejection. Relevant coordinate-only regressions remain passing.
- [x] #2 Record reproducible commands and results for focused Python integration and relevant standalone C++/binding checks in supported Debug/Release configurations; explicitly record any unrun checks. Test fixtures and short-run settings are labelled software/integration checks, not calibrated study settings.
- [x] #3 Update DECISIONS.md D8/D13/D18 as appropriate, implementation_guide.md, training TOML and feature/record documentation, and runnable examples with the approved configuration, transforms, versioned protocol and approximation. Replace the implied hard-coded y/h restriction with configurable y_plus/y_over_h and later TASK-48 selection.
- [x] #4 Document configuration, model, record, replay and checkpoint version/compatibility behavior; show the resolved protocol and input provenance in retained integration evidence. Preserve existing coordinate configuration meaning and historical TASK-45 artifacts; do not silently migrate coordinate data or claim older-source checkpoints are compatible.
- [x] #5 Completion report maps evidence to all acceptance criteria, records remaining limitations and later-task handoff, and distinguishes software/numerical verification from physical validation. No TASK-47 diagnostics, TASK-48 study freeze, full scientific training study or forced-ensemble implementation is claimed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Planning-only update based on inspected current code; recheck the working tree and dependencies before implementation. No implementation is authorized by this update.
1. Re-read TASK-33/43/44/45 handoffs and current training_config.py, experiment.py, run_scripted.py, snapshots.py, records.py, replay.py, learner.py, selection.py and checkpoint.py. Check current tests and retained input/protocol identities; run a focused baseline before source changes.
2. Test-first extend TOML parsing/resolution with actor.mode and conditional feature/default rules. Prove unchanged resolution for existing coordinate-only files, explicit critic choice for state-only runs, all five approved critic lists and pre-work rejection of invalid combinations. Keep TOML version 1 and the existing CLI.
3. Test-first add independent, versioned critic state/combined definitions using the authoritative C++ chi reconstruction and approved transforms. Preserve coordinate-only choices and serialized ordering; update experiment/model construction and strict compatibility only as needed. Do not duplicate the production reconstruction in Python.
4. Resolve a named/versioned state-only numerical protocol from TASK-45 adopted controls and finite limits, checking the matching saved C=kappa start and case/mesh/target/input identities. Keep existing coordinate protocol untouched. Extend dry-run/inspect-json/resolved records with transparent protocol and feature information; do not introduce implicit solver defaults or automatic preparation.
5. Test-first branch shared unforced collection between prescribed-field and frozen flow-dependent solves. Use one frozen behavior snapshot per evaluation, reevaluate outputs as velocity changes, and reuse this path for unperturbed performance checks. Preserve solve accounting, work audits, pause-on-failure, selection and output modes.
6. Build and validate final-equilibrium rows only after convergence. Rebuild actor/critic features from accepted velocity, recompute behavior raw/physical actions, require exact physical-C agreement, and evaluate the base snapshot on those same behavior-flow observations. Retain evaluation/realization IDs and provenance; retain unsuccessful attempts separately without fabricated rows.
7. Extend immutable record publication/owned checkpoint-only records and replay compatibility as needed for final-state semantics. Test atomic complete-group admission, failure/interruption exclusion, independent sampling/reward weights, cross-context/coordinate-data rejection and fixed stored observations during actor updates.
8. Extend checkpoint/restart and export/performance-check integration tests for state-only identities and critic contexts. Verify deterministic compatible resume and rejection of actor-mode, feature/transform or protocol changes; preserve both evidence modes and existing learner/checkpoint schedules.
9. Add small reproducible TOML integration examples and focused success tests for all five feature choices, with nonconstant flow-dependent fixtures that can expose stale initial-state records. Cover numerical/callback budget failure and leakage/compatibility negatives. These checks do not choose production-study settings or add reconverged direction diagnostics.
10. Update decision/guide/TOML/feature/record documentation with the approved agreements and deferred TASK-48 coordinate selection. Run focused and relevant regression suites in supported configurations, record results/gaps and inspect the diff. Verify acceptance and Definition of Done evidence before any later finalization; retain TASK-45 historical evidence unchanged.

Execution authorized by the current user request. Recheck current code and approved inputs; implement the existing ten-step plan in test-first slices, preserving coordinate behavior and historical evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Baseline: 69 TOML/state-feature/callback tests passed after restoring hash-checked ignored TASK-29 target/numerical inputs from the local retained checkout. Implemented TOML actor.mode, five independent versioned critic choices, named TASK-45 protocol, final-equilibrium reconstruction/action equality, realization provenance and shared callback selection. Current focused state tests: 26 passed; coordinate record/replay/experiment/training/selection/checkpoint/TOML regressions: 338 passed. Continuing failure/resume tests and documentation; no scientific study or historical artifact changes.

Completed implementation and objective verification. Final Release: 765 tests passed across 22 relevant Python modules; Debug: 140 state/features/callback/binding/solver tests passed, including all 55 focused TASK-46 checks in each build. Fresh no-Python standalone Debug and Release: all 30 CTest cases passed each; rebuilt Python-enabled CTest builds also passed all 30 each. Existing Git-context-sensitive CTest cases were split as documented; separate BUILD_TESTING=OFF bindings satisfy the existing binding flag contract. CPU float64, one thread; existing old-CUDA-driver warning only. All five committed example TOMLs were inspected, dry-run and actually executed: 2 training admissions and 2 actor/critic steps each. Local evidence and copied logs: runs/task-46/verification/ and runs/task-46/<context>/. Temporary package extension symlink removed. All 220 historical TASK-45 v1 inventory hashes still match. git diff --check passed. docs/task-46-verification.md maps objective test evidence to AC1–8 and records commands, environment workarounds, unrun unrelated suites and limitations. docs/state-equilibrium-training.md documents schemas, protocol, approximations and compatibility. No physical validation, arbitrary learned-policy convergence, older-source restart, online wall-clock enforcement, TASK-47 diagnostics, TASK-48 freeze or TASK-54/55 forcing is claimed.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-14 22:33
---
User approved extending existing TOML for state-only runs, configurable critic y_plus/y_over_h support, and log1p(chi) for critics with the existing authoritative reconstruction. Recorded expanded scope, acceptance criteria, Definition of Done and researched implementation plan. This request authorizes task metadata/planning only; status remains To Do and no implementation or source/document edits have begun.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented explicit state-only TOML training with five independently versioned critic feature choices, named approved TASK-45 controls, frozen callback collection/selection and validated final-equilibrium rows. Same-flow base actions, accepted-C equality, realization provenance, failure exclusion and strict replay/checkpoint compatibility work in both evidence modes without changing coordinate configuration meaning. Added five runnable software-check configs and updated decisions, guide and record/training documentation. Verified 765 Release and 140 Debug Python tests, all 30 standalone CTest cases per build, and actual CLI runs for every example. Commands, AC evidence and limits: docs/task-46-verification.md. Historical TASK-45 evidence remains unchanged; scientific study settings and later diagnostics/forcing remain deferred.
<!-- SECTION:FINAL_SUMMARY:END -->
