---
id: TASK-44
title: Integrate frozen flow-dependent callbacks into nonlinear solves
status: Done
assignee:
  - '@hcairney'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-14 19:37'
labels:
  - decision-needed
milestone: m-7
dependencies:
  - TASK-43
  - TASK-25
  - TASK-32
references:
  - implementation_guide.md
ordinal: 44000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.3; 4.2; 6.5.

Purpose: integrate a frozen state-only behavior actor into implicit nonlinear steady solves. Its parameters/transforms remain fixed throughout a solve, but physical C is reevaluated as the velocity changes; a one-time evaluation on the initial guess is a different model.

Approved TASK-44 design: implicit backward-Euler/Picard steady route only (no forward-Euler callback advancement in this task). Evaluate one batched callback on the initial state and every relaxed candidate velocity; use the candidate-matched C for the full residual and final state. Relax velocity only using the existing explicit control; do not relax coefficients or assume nested fully converged fixed-C solves. Keep the original sustained momentum/profile checks and check stored final C against a fresh actor evaluation at the accepted velocity. For a deterministic unrelaxed callback, require exact agreement initially; any demonstrated need for a tight floating-point allowance must be documented and tested, not assumed. No hidden scientific defaults.

Before coding, specify the production callback array layout, ownership, physical C validation, Python-exception versus numerical-status semantics, and callback work counting including initial, rejected-candidate and final calls. Invalid callback output/exception stops immediately, not via numerical step retries. Frozen inference uses evaluation mode and torch.inference_mode(); callbacks never reward, train, resample or create replay transitions.

Boundary: TASK-45 qualifies coupled tolerances, finite practical budgets, feedback stability, meshes/time steps and alternative initial guesses before state-only training. Keep training initial guesses at the saved unforced C=kappa profile. TASK-43 already owns reconstruction and transform. Preserve the guide contracts; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Implicit backward-Euler steady solves accept one batched flow-dependent callback instead of a prescribed coefficient field; evaluate on the initial velocity and each relaxed Picard candidate, including rejected candidates, with frozen actor parameters/transforms and candidate-matched physical C in the full residual/diagnostics. Velocity alone may be relaxed; no coefficient relaxation, nested fixed-C default, or forward-Euler callback support is introduced.
- [x] #2 Sustained steady acceptance retains the original momentum-residual and interval profile-change criteria and verifies that stored final coefficients equal a fresh deterministic actor evaluation at the accepted velocity (or meet only a separately justified and tested floating-point allowance). A changing-output frozen callback and constant-callback/prescribed-field parity have focused tests.
- [x] #3 The production callback contract documents batch layout/units, CPU float64 shape/order/read-only lifetime, copied physical-C output, value bounds, GIL and exception semantics; callback and coefficient_field modes are mutually exclusive. Invalid output or a raised callback exception stops immediately without numerical retries or partial success; numerical nonconvergence retains its separate status.
- [x] #4 Callback calls including initial, rejected-candidate and final checks are counted against explicit finite work limits. Inference uses a frozen evaluation-mode actor and torch.inference_mode(); callbacks never train, reward, resample, or create replay transitions; failed solves cannot enter eligible replay.
- [x] #5 TASK-44 scope remains implicit callback mechanism and software/numerical tests; TASK-45 owns evidence-based coupled tolerance/budget qualification, feedback stability, mesh/timestep and alternative-initial-guess studies before state-only training.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused standalone C++ and Python integration tests cover scheduling, final agreement, constant-field parity, ownership/validation, finite budgets, callback exceptions, snapshot isolation and noncommitting failures; relevant existing fixed-field regression tests pass in supported builds.
- [x] #2 D18, implementation-guide and interface documentation are updated during implementation with the approved behavior, measured evidence and unresolved TASK-45 calibration; no source or documentation is edited by this planning update.
- [x] #3 Results and commands are recorded with any checks not run; verification is distinguished from physical-model validation. Acceptance criteria and Definition of Done are checked only after implementation evidence is reviewed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Recheck the current C++ Picard/steady solver, prescribed-field binding, TASK-43 feature builder, frozen snapshot adapter, status handling and existing tests. Record the callback ABI and ownership, exact coefficient validation, exception/status boundary and finite callback-call accounting in the task/design before changing code.
2. Add focused failing standalone C++ tests for initial and per-relaxed-candidate refresh, candidate-matched C in full backward-Euler residual and accepted diagnostics, existing sustained steady requirements, constant-callback parity, finite work limits, and noncommitting failure on invalid candidates. Preserve the existing fixed-field path.
3. Implement the minimum callback-enabled implicit steady path: one C field per velocity candidate, velocity-only relaxation, no coefficient lag, full residual with candidate-matched coefficients, step retries only for numerical nonconvergence, and explicit accounting of initial/rejected/final evaluations.
4. Expose a mutually exclusive callback-or-coefficient_field Python binding with a documented batched read-only input, strict physical-C output checks, complete copying, safe GIL/error handling and distinct programming versus numerical failure behavior. Connect the frozen state-only actor through the TASK-43 feature builder, evaluation mode and torch.inference_mode(); no learner/reward/replay/noise work inside callbacks.
5. Add end-to-end Python tests for changing-output frozen actors, deterministic final recomputation/exact stored-field agreement, constant-callback parity, invalid shapes/dtypes/ranges/nonfinite/raised exceptions, exclusivity, no partial successful result, snapshot isolation and callback count/budget behavior. If exact deterministic agreement is not attainable, document/test the smallest justified floating-point allowance rather than choosing a loose threshold.
6. Update D18 and the implementation-guide/API documentation during implementation to record the approved schedule, ABI, failure contract, no coefficient relaxation, explicit-route exclusion and remaining TASK-45 calibration; do not edit documentation or source as part of this planning-only update.
7. Run targeted C++/Python tests plus relevant Debug/Release and no-Python regression checks. Record evidence and limits for each criterion; hand off practical tolerance/budget tuning, mesh/time-step/initial-guess stability and possible attractors to TASK-45. Do not claim physical validation.

Configuration boundary: keep existing TOML/JSON training paths unchanged. Supply an explicit per-call callback work limit to the new Python steady API; do not invent a TOML default. Core callback is synchronous, returns a copied physical field for each candidate; callback exceptions/invalid output propagate, while numerical nonconvergence retains statuses. Record callback count including initial, candidates and terminal check.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented implicit candidate-matched C callback, explicit per-solve callback-call limit/status/count, exact terminal recomputation, strict Python ownership/validation/GIL/error boundary, and frozen state actor adapter. Existing coordinate-only TOML/runner untouched. Focused Python solver/state/snapshot tests: 103 passed. Standalone Debug and Release CTest: 30/30 each using git environment appropriate to runner integration (27 shared + 3 separate). No feedback-stability/physical validation claimed; TASK-45 still qualifies coupled settings.

Verification commands: cmake --build /tmp/channel-rans-task43-standalone -j4; cmake -S . -B /tmp/task44-release -DCMAKE_BUILD_TYPE=Release -DCHANNEL_RANS_BUILD_PYTHON=OFF -DBUILD_TESTING=ON; cmake --build /tmp/task44-release -j4; CTest with GIT_DIR=$PWD/.git GIT_WORK_TREE=$PWD for 27 git-aware checks, runner_integration/reject_inherited_fast_math separately without those variables: 30/30 in Debug and Release. cmake --build /tmp/channel-rans-task43-python --target _channel_rans -j4; PYTHONPATH=/tmp/task44-py OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 TASK25_RUN_SOLVER=/tmp/channel-rans-task43-python/run_solver python -m pytest tests/python/test_flow_callback.py tests/python/test_solver.py tests/python/test_state_features.py tests/python/test_snapshots.py -q: 103 passed; python -m pytest tests/python/test_checkpoint.py -q: 55 passed. Additional selection/training/actions/checkpoint set: 150 passed and 8 failed only when child processes loaded a different installed extension; reran checkpoint in matched PYTHONPATH/sitecustomize environment: 55 passed. Full Python suite not run. git diff --check clean. No physical validation or TASK-45 calibration.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented frozen flow-dependent implicit steady callbacks with candidate-matched physical C, finite counted calls, exact final agreement and distinct callback failure behavior. Added C++/Python tests and D18/API/guide documentation; fixed-field paths and TOML remain unchanged. 30/30 CTest in Debug and Release (appropriate git environment); 103 targeted Python tests and 55 checkpoint tests passed. TASK-45 retains practical coupled qualification; no physical validation claimed.
<!-- SECTION:FINAL_SUMMARY:END -->
