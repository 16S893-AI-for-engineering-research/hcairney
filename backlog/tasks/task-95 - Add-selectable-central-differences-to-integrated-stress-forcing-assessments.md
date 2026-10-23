---
id: TASK-95
title: Add selectable central differences to integrated-stress forcing assessments
status: Done
assignee:
  - '@pi'
created_date: '2026-10-23 06:32'
updated_date: '2026-10-23 06:40'
labels: []
dependencies: []
references:
  - TASK-92
  - TASK-94
documentation:
  - docs/integrated-stress-solver.md
  - docs/task-92-direct-assessment.md
type: feature
ordinal: 97000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-94 found improved local derivative agreement with central differences but did not establish full convergence. User authorizes software implementation exposing forward/central selection through the TASK-92 frozen-actor forcing assessment, not an experimental launch. Preserve existing defaults, physics, actors, cases, references, tolerances, line search and budgets. Supply a separate central-1e-8 example; no retained-actor assessment, new reference generation or RL integration.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Solver accepts fd_scheme forward or central, defaults to unchanged forward behavior, and central probes reevaluate the full callback with honest finite-probe failures and budget accounting.
- [x] #2 Assessment JSON exposes and records the resolved scheme; inspection/approval bind it and comparison rejects different derivative settings while historical artifacts remain readable.
- [x] #3 Independent derivative and real-core solver/assessment tests cover accuracy, callback feedback, validation, probe failures, budgets and historical compatibility without weakening existing tests.
- [x] #4 Documentation and separate central-1e-8 example describe selection, doubled derivative work and unchanged budgets; no assessment is launched.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve the existing forward path and add validated fd_scheme with two-sided full residual probes and unchanged work limits.
2. Exercise analytic derivative accuracy first, then real-core feedback, failures and budgets.
3. Reuse assessment control resolution and recorded protocols so selection binds approval and comparisons; test omitted historical forward settings and central routing.
4. Add separate central-1e-8 config and document inspect/approve workflow and cost. Run core-backed regressions and finish software-only handoff; no assessment launch.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Baseline: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_steady_solver.py tests/python/test_steady_solver_contract.py tests/python/test_direct_assessment.py tests/python/test_ensemble_assessment.py -q: 245 passed in 20.18s. Test-first analytic polynomial test failed as intended because _jacobian lacked scheme; implementation then passed. Existing assessment resolution already uses authoritative solver defaults/validation, so no duplicate assessment parser or schema change is required. Added central feedback/root, budget, approval, inspection, comparison and historical-report checks. Focused suite including diagnostics now 303 passed, zero skips in 21.97s. No assessment launched.

FINAL VERIFICATION: exact command OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 TASK25_RUN_SOLVER="$PWD/build/python/cp311-cp311-linux_x86_64/Release/run_solver" /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_central_differences.py tests/python/test_stress_diagnostics.py tests/python/test_steady_solver.py tests/python/test_steady_solver_contract.py tests/python/test_direct_assessment.py tests/python/test_ensemble_assessment.py tests/python/test_ensemble_pretrain.py tests/python/test_binding_contract.py tests/python/test_flow_callback.py tests/python/test_callback_spike.py tests/python/test_forced_solver.py tests/python/test_solver.py -q. Result: 430 passed, 0 failed, 0 skipped, 25.98s. One existing CUDA-driver initialization warning during CPU pretraining test; no test failure. Environment Python 3.11.15, NumPy 2.4.6, PyTorch 2.14.1+cu130; actual core /home/hcairney/miniforge3/envs/channel-rans-dev/lib/python3.11/site-packages/channel_rans/_channel_rans.cpython-311-x86_64-linux-gnu.so. Existing core reused, no C++ changes/build.
Additional checks: python -m compileall -q python/channel_rans/steady_solver.py tests/python/test_central_differences.py tests/python/test_direct_assessment.py tests/python/test_steady_solver_contract.py passed. git diff --check passed; new config/test git diff --no-index --check /dev/null showed no diagnostics (normal difference exit 1). Reviewed all changed files; historical configs, artifacts, actors and run directories untouched. No retained-actor assessment, inspection/approval for a real launch, training or reference generation performed; launch/worker tests use bounded synthetic fixtures and mocked supervision only.
Acceptance evidence: AC1 test_central_differences.py analytic coupled cubic/second-order accuracy, explicit-forward parity, negative/unrepresentable/nonfinite probes and partial two-sided budgets; real-core callback/root tests on uniform/tanh and local/neighbour feedback in test_steady_solver_contract.py. AC2 test_direct_assessment.py checks real inspection and scheme approval invalidation, central case requests, actual synthetic frozen worker trace/fresh starts, central and omitted-scheme historical reports, different-scheme rejection and historical-to-explicit-forward comparison. AC3 all 430 core-backed tests pass with zero skips; existing expectations retained and feedback tests expanded to both schemes. AC4 shipped-config test verifies central example differs only by scheme/step; docs/integrated-stress-solver.md and docs/task-92-direct-assessment.md document 2N cost, same budgets, historical meaning and separate launch approval.
Final design: assessment resolver and recorded-protocol path already share solver defaults/validation, so adding the authoritative control automatically exposes it throughout inspection, worker routing, saved requests/reports and strict comparisons; no redundant parser or schema change. fd_relative_step stays 1e-7 unless explicitly set, even for central. Separate central example selects 1e-8 without claiming qualification or increasing any limits.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented selectable forward/central Newton derivatives with full callback feedback and unchanged default behavior/work limits. TASK-92 assessment JSON resolves, approval-binds, records and compares fd_scheme; historical omitted settings mean forward. Separate configs/task90-stage2-integrated-stress-central-v2.json selects central-1e-8. Added independent numerical and actual-core solver/assessment coverage: 430 passed, zero failures/skips. No experimental assessment or historical artifact changes.
<!-- SECTION:FINAL_SUMMARY:END -->
