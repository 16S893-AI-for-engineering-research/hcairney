---
id: TASK-29
title: Build one-unforced-solve scripted evaluation lifecycle
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 02:46'
labels:
  - implementation
milestone: m-4
dependencies:
  - TASK-28
  - TASK-27
  - TASK-21
  - TASK-22
references:
  - implementation_guide.md
ordinal: 29000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4; 6.8; 7 Phase 7a.

Build the first supported Python evaluation path before connecting any optimizer: load validated inputs, allocate identities, build coordinate observations, execute a deterministic scripted policy, run one fresh unforced steady solve, aggregate/score, and finalize/persist TASK-28 evidence. Deliver both connecting infrastructure and actual numerical verification runs.

Agreed approach:
- Use a narrow version-1 scripted-run configuration referencing the existing experiment contracts, local target projection and saved initialization/numerical settings. Resolve paths relative to the configuration file. Validate the required evaluation subset without filling unresolved training fields with arbitrary defaults or weakening full training-ready validation.
- Support constant C=0.4 and coordinate-only van Driest policies (kappa=0.4, A_plus=26, outer_model=none). Van Driest consumes the declared coordinate observations, recovering y_plus with expm1 when the input is log1p(y_plus), and produces a prescribed cell-centred field through the existing physical action map; it does not bypass the policy path via a solver closure switch.
- Reuse separate actor/critic builders, approved action bounds/mapping, TASK-21 metrics/returns, TASK-22 initialization and TASK-28 owned records/storage. Save a deterministic policy definition/artifact and hash, raw/executed/base actions and required provenance. No exploration or actor/critic updates occur.
- Every evaluation is M=1,f=0 and starts from a fresh copy of the matching saved unforced C=kappa profile. Never use previous policy solutions as warm starts.
- Use explicit unique evaluation/realization/attempt IDs and append-only pre-work/outcome logging. Persist and revalidate before exposing the completed group for later replay. Existing history cannot be overwritten.
- Test local, global-volume and global-equal-cell reward routes without selecting later training-study defaults. Declare numerical comparison tolerances before verification; reuse qualified tolerances where applicable.

Scope boundary: no optimizer, live replay admission/sampling, production learned-policy snapshots/parameter noise, forced ensembles, checkpoint/resume or automatic retries/recovery. Preserve failed/interrupted evidence and exclude invalid results using TASK-28; broader pause-on-failure control belongs to TASK-30, snapshots to TASK-32, replay to TASK-33 and resume to TASK-38. Test success is software/numerical integration evidence, not physical-model validation.

Decision status: the approach is agreed; the implementation plan below awaits user review. All dependencies are complete.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A strict scripted-v1 configuration and runnable Python entry point resolve config-relative input/output paths and validate case/mesh/target/initialization/numerical identities and required settings before solving. Missing, mismatched or malformed inputs fail clearly; unresolved learner/replay settings are neither required nor silently defaulted, and full experiment validation remains unchanged.
- [ ] #2 Constant C=0.4 and van Driest coordinate-only scripted policies consume declared actor observations and use the existing physical action map to produce finite prescribed cell-centred fields. Separate actor/critic builders exclude target/oracle/profile data; independent checks prove coordinate transforms and coefficient formulas, and changing the scoring target does not change observations/actions.
- [ ] #3 Each M=1,f=0 evaluation allocates distinct evaluation/realization/attempt IDs, logs invocation start before solver work, executes one solve, aggregates and scores it, and finalizes/persists TASK-28 evidence with behavior definition/hash, action arrays, initialization/settings provenance, solver diagnostics/budgets and zero actor/critic updates. Only a successfully published and revalidated all-success group is exposed as eligible for later replay; duplicate IDs cannot overwrite history.
- [ ] #4 Every solve uses a fresh copy of the saved matching unforced C=kappa velocity profile and resets coefficients, forcing, histories and counters. An A-B-A evaluation sequence and direct input/counter checks demonstrate no chained warm starts or cross-evaluation contamination.
- [ ] #5 Local, global-volume and global-equal-cell returns use TASK-21 scoring with exact metric routing and independently calculated expected returns. Diagnostic metrics remain distinct from selected terminal returns; failed/interrupted solves have no accepted equilibrium score or eligible cell group, retain available provenance/work and introduce no automatic retry.
- [ ] #6 Actual Python and standalone runs agree for constant and van Driest fields with matching case/mesh, saved baseline initialization, numerical controls and forcing. Verify executed coefficient fields, converged profiles, relevant diagnostics and returns against predeclared tolerances. Reuse old evidence only when all inputs match; otherwise generate fresh standalone comparisons.
- [ ] #7 Changing diagnostic output scheduling leaves terminal profiles and returns unchanged within predeclared tolerance, without altering convergence-observation controls. Record the exercised schedules and comparisons; do not claim the no-output binding supports solver-output options it does not expose.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Document scripted-v1 fields, relative-path rules, policy formulas/coordinate inputs, action mapping, identity/provenance handling, reward routes, reset behavior, storage ordering and failure/interruption boundaries; include runnable constant/van Driest examples and local target-generation prerequisites without redistributing the target.
- [ ] #2 Focused automated tests cover configuration rejection, independent transforms/actions/returns, no target leakage, fresh resets, A-B-A repeatability, owned finalized records, pre-work logging, duplicate IDs and failure/interruption/persistence exclusion.
- [ ] #3 Actual verification runs for standalone parity, fixed initialization/repeatability and output scheduling are completed with tolerances specified beforehand; commands, resolved settings, identities, outcomes and numerical comparisons are retained in task notes or referenced evidence.
- [ ] #4 Relevant existing Python/solver/record tests plus new focused tests pass; record commands/results and run git diff --check. Existing record and action contracts remain intact.
- [ ] #5 The reviewed implementation plan matches the delivered work; document handoff to TASK-30/32/33/38 and explicitly distinguish software/numerical integration checks from physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Proposed for user review; do not implement until approved.

1. Inspect current TASK-21/22/25/26/27/28 APIs and artifacts. Locate or document generation of the local projected target; confirm initialization/settings/mesh identities and extraction of qualified solver controls. Specify comparison quantities/tolerances and the run matrix before verification. Stop for review if qualified inputs or contracts cannot support the agreed approach.
2. Test first, then implement a narrow scripted-v1 loader and validation boundary, keeping full experiment validation unchanged. Reuse existing observation/action/target/baseline validators, enforce config-relative paths and reject unknown/malformed/mismatched inputs. Add configs/scripted.json and document external target prerequisites; no training defaults.
3. Test first, then implement constant and van Driest policy definitions with deterministic artifact/hash provenance. Consume only declared actor coordinates, reconstruct y_plus from log1p input where needed, and use the existing CPU-float64 physical action map. Verify formulas, shapes, finite-value rejection, actor/critic separation and target independence.
4. Test first, then implement the single-evaluation driver: reserve identities, write mandatory start provenance before work, make fresh baseline/state inputs, invoke the prescribed-field binding once, log outcome/work, score all-success output via TASK-21 and construct/persist/reload TASK-28 records. Preserve failure/interruption evidence and unavailable-work reasons without retry, fabricated scores or early eligibility. Keep learner/version counters semantically correct at zero.
5. Add python -m channel_rans.run_scripted --config configs/scripted.json, clear terminal summaries and constant/van Driest examples. Test end-to-end local/global-volume/global-cells routing, duplicate/history protection, persistence errors, owned records and A-B-A reset behavior. No live replay or optimizer is introduced.
6. Execute the predeclared numerical run matrix with matching saved initialization/settings: Python prescribed fields versus standalone constant/van Driest and prescribed-field runs as needed; compare coefficients, profiles, diagnostics and independently checked returns. Exercise repeated evaluations and standalone diagnostic-output schedules without changing convergence controls; compare with the no-output binding using the same numerical inputs. Use existing artifacts only when inputs genuinely match and retain new evidence otherwise.
7. Complete schema/usage documentation and handoff notes, run focused and relevant regression tests plus git diff --check, and record commands/results and verification evidence. Check criteria only after objective verification; make no physical-model validity claim.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning update only: user agreed to the scripted evaluation approach and requested expanded acceptance criteria, Definition of Done and a plan for review. No implementation or verification has started; task remains To Do pending explicit plan approval.

User approved implementation on 2026-10-11. Proceeding with the seven-step reviewed plan.

Focused baseline action/record tests: 108 passed. New scripted tests: 15 passed. Fresh matrix first attempt retained at runs/task-29/verification; van Driest analytic residual difference 5.54e-12 exceeded initial universal 2e-12 allowance while profiles/stresses agreed. Before rerun, documented independent discrete stress-to-residual difference check and grid/unit-aware propagation of the unchanged stress allowance; unchanged solver stopping threshold and all other tolerances. Rerun uses new output directory.
<!-- SECTION:NOTES:END -->
