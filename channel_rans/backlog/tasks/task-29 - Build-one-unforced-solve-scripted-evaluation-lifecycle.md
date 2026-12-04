---
id: TASK-29
title: Build one-unforced-solve scripted evaluation lifecycle
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 02:53'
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
- [x] #1 A strict scripted-v1 configuration and runnable Python entry point resolve config-relative input/output paths and validate case/mesh/target/initialization/numerical identities and required settings before solving. Missing, mismatched or malformed inputs fail clearly; unresolved learner/replay settings are neither required nor silently defaulted, and full experiment validation remains unchanged.
- [x] #2 Constant C=0.4 and van Driest coordinate-only scripted policies consume declared actor observations and use the existing physical action map to produce finite prescribed cell-centred fields. Separate actor/critic builders exclude target/oracle/profile data; independent checks prove coordinate transforms and coefficient formulas, and changing the scoring target does not change observations/actions.
- [x] #3 Each M=1,f=0 evaluation allocates distinct evaluation/realization/attempt IDs, logs invocation start before solver work, executes one solve, aggregates and scores it, and finalizes/persists TASK-28 evidence with behavior definition/hash, action arrays, initialization/settings provenance, solver diagnostics/budgets and zero actor/critic updates. Only a successfully published and revalidated all-success group is exposed as eligible for later replay; duplicate IDs cannot overwrite history.
- [x] #4 Every solve uses a fresh copy of the saved matching unforced C=kappa velocity profile and resets coefficients, forcing, histories and counters. An A-B-A evaluation sequence and direct input/counter checks demonstrate no chained warm starts or cross-evaluation contamination.
- [x] #5 Local, global-volume and global-equal-cell returns use TASK-21 scoring with exact metric routing and independently calculated expected returns. Diagnostic metrics remain distinct from selected terminal returns; failed/interrupted solves have no accepted equilibrium score or eligible cell group, retain available provenance/work and introduce no automatic retry.
- [x] #6 Actual Python and standalone runs agree for constant and van Driest fields with matching case/mesh, saved baseline initialization, numerical controls and forcing. Verify executed coefficient fields, converged profiles, relevant diagnostics and returns against predeclared tolerances. Reuse old evidence only when all inputs match; otherwise generate fresh standalone comparisons.
- [x] #7 Changing diagnostic output scheduling leaves terminal profiles and returns unchanged within predeclared tolerance, without altering convergence-observation controls. Record the exercised schedules and comparisons; do not claim the no-output binding supports solver-output options it does not expose.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Document scripted-v1 fields, relative-path rules, policy formulas/coordinate inputs, action mapping, identity/provenance handling, reward routes, reset behavior, storage ordering and failure/interruption boundaries; include runnable constant/van Driest examples and local target-generation prerequisites without redistributing the target.
- [x] #2 Focused automated tests cover configuration rejection, independent transforms/actions/returns, no target leakage, fresh resets, A-B-A repeatability, owned finalized records, pre-work logging, duplicate IDs and failure/interruption/persistence exclusion.
- [x] #3 Actual verification runs for standalone parity, fixed initialization/repeatability and output scheduling are completed with tolerances specified beforehand; commands, resolved settings, identities, outcomes and numerical comparisons are retained in task notes or referenced evidence.
- [x] #4 Relevant existing Python/solver/record tests plus new focused tests pass; record commands/results and run git diff --check. Existing record and action contracts remain intact.
- [x] #5 The reviewed implementation plan matches the delivered work; document handoff to TASK-30/32/33/38 and explicitly distinguish software/numerical integration checks from physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Approved by user request to implement on 2026-10-11.
1. Inspect existing TASK-21/22/25/26/27/28 contracts and matching local inputs; declare the numerical matrix and tolerances before standalone verification.
2. Test and implement scripted-v1 input resolution/validation without resolving training defaults; generate local target/numerical prerequisites from the saved TASK-22 package.
3. Test and implement constant/van Driest coordinate policies through the existing physical action map, with deterministic hashed definitions and independent formula checks.
4. Test and implement unique identity reservation, pre-work/outcome journaling, fresh saved-baseline inputs, exactly one solve, TASK-21 scoring and TASK-28 finalize/publish/reload; retain incomplete evidence without retries.
5. Add module entry point and constant/van Driest examples; test all reward routes, owned records, A-B-A resets, leakage exclusion, duplicates, interruption and persistence exclusion.
6. Execute fresh matching standalone analytic/prescribed comparisons and disabled/scheduled outputs. Retain the first failed residual-tolerance check; independently propagate the unchanged face-stress allowance through the discrete derivative before a new-directory rerun. Do not change solver controls or other tolerances.
7. Document schema, ordering, boundaries and TASK-30/32/33/38 handoff; run Python, standalone and baseline regressions plus diff checks. Preserve the hashed historical baselines.py script: portable initialization validator is its unchanged v1 implementation, with compatibility checked against the old validator.

Input validation additionally exposes owned construction-only Solver.geometry to check actual C++ faces before work; this avoids any probe solve. The solve result geometry contract remains unchanged.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning update only: user agreed to the scripted evaluation approach and requested expanded acceptance criteria, Definition of Done and a plan for review. No implementation or verification has started; task remains To Do pending explicit plan approval.

User approved implementation on 2026-10-11. Proceeding with the seven-step reviewed plan.

Focused baseline action/record tests: 108 passed. New scripted tests: 15 passed. Fresh matrix first attempt retained at runs/task-29/verification; van Driest analytic residual difference 5.54e-12 exceeded initial universal 2e-12 allowance while profiles/stresses agreed. Before rerun, documented independent discrete stress-to-residual difference check and grid/unit-aware propagation of the unchanged stress allowance; unchanged solver stopping threshold and all other tolerances. Rerun uses new output directory.

Fresh verification-v2 completed all eight policy/closure/output-schedule comparisons and A-B-A plus all reward routes. Compact evidence: docs/task-29/comparison.json; target-bearing full runs remain under ignored runs/task-29/verification-v2. Max velocity difference 3.55e-15 m/s; coefficient difference 5.55e-17; face-stress difference 7.72e-14; residual difference 5.54e-12 explained by discrete balance within 1.07e-16. Initial attempt to share the baseline validator by modifying scripts/baselines.py invalidated retained TASK-22 byte-hash evidence, so restored that historical script unchanged and retained a portable unchanged v1 validator in the package. Final CTest/regressions pass after restoration.

Final evidence regenerated after construction-only Solver.geometry addition at runs/task-29/verified and summarized in docs/task-29/comparison.json. Strict loader validates original experiment before explicit scripted target/reward overlays and validates actual C++ faces before reserving output. Tests include a fully re-signed but wrong actual mesh rejection, no probe solve, owned geometry, fresh actual solver input/counter checks, target independence and portable/frozen validator compatibility. Final commands: cmake -S . -B build/task29-release -DCMAKE_BUILD_TYPE=Release -DCHANNEL_RANS_BUILD_PYTHON=OFF; cmake --build build/task29-release -j4; build/task-4-python-final/release-venv/bin/python -m pip install --no-build-isolation --no-deps .; same Python scripts/verify_scripted.py --run-solver build/task29-release/run_solver --output runs/task-29/verified; TASK25_RUN_SOLVER=$PWD/build/task29-release/run_solver same Python -m pytest tests/python -q (303 passed, existing CUDA-driver warning, CPU-only scripted path); ctest --test-dir build/task29-release --output-on-failure (29/29); same Python -m pytest tests/test_baselines.py tests/test_action_sensitivity.py tests/test_physical_target.py -q (18 passed and 9 subtests); git diff --check passed. Logs retained in docs/task-29/. AC1 loader/rejection/actual-face tests; AC2 independent formula/transform/leakage tests; AC3 actual publication/reload/pre-work/duplicate/storage tests and evidence; AC4 A-B-A plus owned actual input/counter tests; AC5 all independently computed returns and real failure/interruption checks; AC6 eight fresh analytic/prescribed comparisons; AC7 paired schedule comparisons are exactly unchanged. DoD documentation/examples, 26 focused checks, retained numerical report, regressions, and reviewed-plan handoff are complete. No optimizer/live replay/snapshots/recovery/resume; TASK-30/32/33/38 retain those responsibilities. Binding has no diagnostic-output or wall-clock timeout capability: no such feature is claimed. These checks are software/numerical integration evidence, not physical-model validation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented strict scripted-v1 loading and runnable constant/van Driest prescribed-field evaluations with config-relative paths, actual mesh inspection, fresh saved-baseline resets, deterministic hashed behavior/action provenance, unique append-only invocation records, TASK-21 scoring and TASK-28 publish/reload exclusion boundaries. Added runnable examples, local target prerequisites and TASK-30/32/33/38 handoff documentation. Verified 303 Python tests, 29 standalone CTest checks, 18 input regressions plus 9 subtests, exact A-B-A/output-schedule invariance and eight fresh matched standalone comparisons. Evidence: docs/task-29/comparison.json and test logs; full local target-bearing runs: runs/task-29/verified. Retained initial residual-tolerance failure and documented independent stress-to-residual allowance propagation before rerun. git diff --check passed. No physical-model validation claim.
<!-- SECTION:FINAL_SUMMARY:END -->
