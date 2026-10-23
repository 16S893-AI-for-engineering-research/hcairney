---
id: TASK-91
title: Implement an opt-in integrated-stress steady solver
status: Done
assignee:
  - '@pi'
created_date: '2026-10-23 03:43'
updated_date: '2026-10-23 04:06'
labels: []
dependencies: []
references:
  - TASK-90
  - bindings/solver.cpp
  - src/MomentumFlux.cpp
  - src/CoefficientField.cpp
  - src/Implicit.cpp
  - python/channel_rans/forcing_pilot.py
documentation:
  - docs/implement_steady_solver.md
type: feature
ordinal: 93000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Motivation and agreed scope
The assessment runs/task-90/stage2/w8-tanh-s7600111-v1 recorded 96/96 retries_exhausted outcomes with zero accepted timesteps. This does not prove that the frozen actors lack steady solutions, nor establish why Picard failed. Deliver a small opt-in direct steady solver as an alternative numerical route, not a claim of unique roots, time-dependent stability, physical accuracy or learned-actor robustness.

The reviewed specification is docs/implement_steady_solver.md; read it completely before implementation. This task and that document contain the agreement; no prior conversation is required. Deliver python/channel_rans/steady_solver.py, focused software tests and short usage examples as one cohesive task. The separate keyword-only solve_integrated_stress entry point accepts existing core settings, initial_velocity, exactly one of coefficient_field/closure_callback, optional forcing and direct-solver controls. Construct one core Solver per invocation, reuse its geometry, evaluate_transport and validate_forcing, and leave Solver.solve_to_steady unchanged.

## Required numerical contract
For N cells, integrate target_tau[N]=0 backwards with target_tau[i]=target_tau[i+1]+dy[i]*(G+f[i]); missing forcing means a fresh zero field. Do not project forcing or clip signed target stresses. Use N velocity unknowns and N non-centreline stress residuals F=model_tau-target_tau. Fixed scales are u_tau=sqrt(G*h), x=U/u_tau, q=F/(G*h). q is equation-balance error, not DNS error. The merit function phi=0.5*dot(q,q) is for trial acceptance only.

Use a dense forward finite-difference Jacobian in x, reevaluating the full flow-dependent closure at every probe; solve J@delta_x=-q with numpy.linalg.solve. Use Armijo phi_trial <= phi+c*alpha*dot(q,J@delta_x), starting alpha=1. Configurable defaults: c=1e-4, backtracking factor=0.5, maximum 25 trials including the full step. A nonfinite direction/matrix/slope or finite nonnegative predicted slope fails explicitly; no alternate direction or regularization. Reject nonfinite line-search velocities without invoking the callback/operator and reject transport numerical failures during trials by backtracking. Callback errors/invalid outputs propagate. Failed derivative probes stop numerically without automatic perturbation tuning. Trial limits do not imply no smaller successful step exists.

Success requires both max(abs(F))/(G*h) and max(abs((unforced_rhs+f)/G)) below their declared tolerances. Verify the identity (unforced_rhs[i]+f[i])/G=(F[i+1]-F[i])/(G*dy[i]), with F[N]=0, using a roundoff-aware allowance. Use the production RHS for momentum acceptance. Check convergence before stagnation and before blocking another update; the final allowed update still gets checked. Stagnation is an accepted scaled relative update <= configurable 1e-12 while residual criteria fail, or a trial identical to the current velocity. Before success repeat final transport checks and, in callback mode, require exactly equal applied coefficients from a fresh callback call. Final confirmation consumes budgets.

## Input, ownership and result contracts
Preserve exact native float64 ndarray shape/finiteness/contiguity contracts. Fixed C is finite and nonnegative; callback C is in [0,1]. Every callback receives a fresh owned read-only velocity; copy returned coefficients before subsequent calls. Preserve production cell-centred feature reconstruction, scaling, stencils, interpolation and bounds; do not substitute momentum face shear for feature shear. Freeze weights/inference settings; callback diagnostic counters may change. No caller-array mutation, retained-input reuse, hidden warm starts or core-state mutation.

Return a direct-solver-specific result: status/reason, last accepted velocity and associated coefficients, target/model stresses, stress mismatch, forced momentum residual, maximum normalized errors, accepted-update/evaluation/callback counts and scalar iteration trace. All results are independently owned. Failed probes must not replace accepted data; preserve the initial state when no update is accepted, and represent unavailable diagnostics as unavailable rather than zeros. Explicit finite Newton/evaluation/callback budgets are checked before work, including initial calls, probes, trials and final confirmation. Invalid inputs, callback exceptions and interrupts propagate. Distinguish numerical, singular-system, failed-descent, internal-consistency, line-search, stagnation and budget outcomes; no fabricated time-advancement result or forced energy diagnostics.

## Verification boundary and exclusions
Use bounded synthetic fixtures and existing binding/callback regressions only. Laminar and fixed-C expectations must be independently reconstructed discrete solutions, not another Newton invocation or unadjusted continuous cell averages. The test-only stable stress inversion is specified in the document; for cell j use interior_centre_distances_m[j-1]. Synthetic manufactured forcing must obey the existing zero-integral contract.

No new C++ solver/binding, configuration-schema mode, external numerical dependency, sparse/autodiff derivatives, performance work, trust regions, continuation, alternative unknowns, timestep fallback or automatic recovery. No assessment/training/replay integration, actor selection, retained-ensemble actor solves, experimental reference generation, sweeps or historical-artifact/default changes. Any actor qualification is a separately approved future task, not a dependency on completing TASK-90.

## Handoff
Inspect current bindings/solver.cpp, src/MomentumFlux.cpp, src/CoefficientField.cpp, src/Implicit.cpp and existing tests before writing the execution plan. The worker may choose and justify remaining result-field names, residual/work defaults and roundoff allowance through existing conventions and tests; do not reopen agreed numerical scope silently. Creating this task records future work only; do not begin implementation or launch experiments as part of task creation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A separate keyword-only Python solve_integrated_stress API in python/channel_rans/steady_solver.py supports exactly one prescribed coefficient field or deterministic frozen closure, optional validated forcing and existing core settings, reusing one core Solver without changing the time-advancement API or production operator.
- [x] #2 Target-stress integration, wall/centreline conditions, signed stresses and the roundoff-aware stress-difference/production-RHS identity are verified on uniform and stretched meshes; absent forcing is zero and supplied forcing is validated without alteration.
- [x] #3 Independent discrete fixtures for laminar C=0, constant prescribed C and spatially varying prescribed C recover expected velocities and stresses from non-root starts on uniform and stretched meshes, with both residual tolerances satisfied. Include valid nonzero forcing and signed interior target stresses; expectations use test-only stable stress inversion, not this solver itself.
- [x] #4 Small deterministic smooth flow-dependent and neighbour-dependent callbacks recover known discrete roots. Independent central-difference comparisons on smooth synthetic cases detect frozen coefficients or omitted cross-cell feedback; bounded nonsmooth/shear-sign cases exercise honest acceptance/failure without requiring universal convergence.
- [x] #5 Dimensionless forward differences, numpy.linalg.solve and the specified Armijo rule are tested, including a full accepted step, backtracking, configurable 25-trial default, invalid controls, unrepresentable probes, singular systems, nonfinite directions and failed predicted descent. No silent fallback or regularization occurs.
- [x] #6 Nonfinite line-search velocities skip callback/operator work; transport numerical failures reject the trial and backtrack; numerical derivative/current-state failures stop appropriately. Trial exhaustion has an explicit reason, while callback exceptions, invalid callback outputs and interrupts propagate without being mislabeled as numerical trial failures.
- [x] #7 Success requires both stress and production-RHS momentum tolerances plus final confirmation. Tests cover already-solved initial states, stress-only tolerance satisfaction, convergence before stagnation, the last allowed update, identical trials, configurable relative-update stagnation and internal identity inconsistency.
- [x] #8 Final callback reevaluation requires exact applied-coefficient equality; changed output raises a contract error. Tests verify fixed-C nonnegative versus callback [0,1] bounds, native float64 contracts, fresh read-only callback inputs, copied reusable output buffers, unchanged caller/retained arrays and independently owned results across invocations.
- [x] #9 Finite Newton, residual-evaluation, callback and line-search limits are validated and enforced before work. Tests account for initial calls, derivative probes, accepted/rejected/nonfinite trials, failed evaluations and final confirmation, including exhaustion during a Jacobian or confirmation; counters reflect actual attempted work.
- [x] #10 Results contain explicit status/reason, associated last-accepted state/coefficients and diagnostics, normalized errors, work counts and scalar trace. Failure tests prove rejected probes never replace accepted data, the initial state survives zero accepted updates, and missing diagnostics are unavailable rather than fabricated zeros.
- [x] #11 Usage documentation demonstrates prescribed C and the existing frozen callback interface, lists controls/defaults and result units, explains stress error versus physical error, convergence versus stagnation and root versus stability, and notes core time controls are validated but unused by this entry point.
- [x] #12 Focused new tests and relevant existing binding/callback regressions pass with the actual core extension exercised. Existing convergence tests, production features/operator, historical settings/artifacts and assessment/training workflows remain unchanged; no retained-actor assessment or experimental solve is needed or launched.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record exact test/build commands, environment, pass/fail/skip counts and reasons in task notes; confirm the new core-backed fixtures actually ran rather than treating unavailable-extension skips as verification.
- [x] #2 Review tests against each acceptance criterion and record concrete evidence, including independent laminar/fixed-C expectations and smooth coupled derivative checks. Software correctness is not labeled physical validation or actor robustness.
- [x] #3 Document all chosen public control defaults, tolerance units, roundoff-consistency allowance, result fields and failure/budget precedence; keep the reviewed specification and shipped usage consistent.
- [x] #4 Run repository whitespace/diff checks and review changed files for caller ownership, unchanged production paths and scope exclusions. Preserve existing tests instead of loosening them to accommodate the new solver.
- [x] #5 Final handoff lists API/example locations, verification evidence and known limitations; explicitly states that no actor comparison, reference-generation experiment or training run was performed and that experimental qualification requires separate approval.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Pin local controls/result contracts after reviewing the core bindings, transport/interpolation code and callback regressions.
2. Add independent discrete fixed-C fixtures first; implement stress integration, production residual/identity checks and owned inputs/results.
3. Add scaled coupled finite differences, dense Newton/Armijo and explicit failure/budget handling; test each boundary with bounded fixtures.
4. Verify smooth neighbouring callback derivatives, deterministic confirmation, array contracts and work accounting.
5. Document defaults, units, precedence and fixed/frozen usage; run focused core-backed and existing binding/callback tests and diff checks. No actor experiments.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reviewed the full agreed specification plus current solver binding, momentum flux, coefficient interpolation, implicit callback contract and existing regressions. Added independent discrete uniform/tanh laminar, constant-C and varying-C fixtures, including signed stress and zero-integral forcing. First red run failed on the intentionally absent module; initial core-backed slice passed 12 tests. Current expanded suite passes 145 tests.
Baseline: /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_binding_contract.py tests/python/test_flow_callback.py tests/python/test_forced_solver.py tests/python/test_solver.py -q: 82 passed, 6 failed solely because TASK25_RUN_SOLVER was not set (existing standalone parity tests); final run will set the matched Release run_solver path. No skips.
Chosen local defaults: stress 1e-9 and momentum 1e-8 (dimensionless), forward-difference 1e-7, relative update 1e-12, Newton 50, residual/callback budgets 10000 each, agreed Armijo/backtracking/trial defaults unchanged. Result dictionary uses explicit direct-solver statuses, owned arrays and scalar trace. Identity allowance uses 64*binary64-epsilon times source/stress/accumulation magnitudes divided by G*dy; long-double arithmetic is used only for this bound/comparison and safe relative-update arithmetic, not root evaluation or derivatives. Boundary bookkeeping fixtures explicitly use fd_relative_step=1e-4 to avoid linear forward-difference cancellation setting their iteration counts; independent nonlinear fixtures exercise the shipped 1e-7 default.

FINAL VERIFICATION (software verification only)
Environment: /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python; Python 3.11.15, NumPy 2.4.6, pytest 9.1.1, PyTorch 2.14.1+cu130 (small fixtures executed on CPU); Linux x86_64/glibc 2.28. Core rebuilt from this checkout with /usr/bin/g++ 8.5.0, /usr/bin/cmake 3.26.5, Release, C++17, fast_math=False, BUILD_TESTING=OFF, Python and existing test-only binding/callback probes enabled. Loaded extension: /home/hcairney/miniforge3/envs/channel-rans-dev/lib/python3.11/site-packages/channel_rans/_channel_rans.cpython-311-x86_64-linux-gnu.so.
Build command (passed): /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pip install --no-deps --no-build-isolation -e .
Final test command (passed): TASK25_RUN_SOLVER="$PWD/build/python/cp311-cp311-linux_x86_64/Release/run_solver" /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_steady_solver.py tests/python/test_steady_solver_contract.py tests/python/test_binding_contract.py tests/python/test_flow_callback.py tests/python/test_callback_spike.py tests/python/test_forced_solver.py tests/python/test_solver.py -q
Result: 261 passed, 0 failed, 0 skipped in 5.04s; 159 new tests plus 102 existing regressions. This is actual core-backed verification, not unavailable-extension skips. Baseline path-only failures were resolved without modifying existing tests.
Additional checks passed: /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m compileall -q python/channel_rans/steady_solver.py tests/python/test_steady_solver.py tests/python/test_steady_solver_contract.py; git diff --check; git diff --no-index --check /dev/null <path> for each of the four new files (normal diff exit 1 allowed, empty diagnostics required). The latter found an extra EOF blank line, which was removed before the passing check. An attempted environment-local cmake --version path did not exist; the actual build uses /usr/bin/cmake, confirmed as 3.26.5. Both Python usage blocks in docs/integrated-stress-solver.md were executed with the real extension; the second supplied a newly constructed tiny synthetic state-only actor, and both converged.
Acceptance evidence:
AC1: keyword-only API/exclusive-input validation; test_one_core_per_invocation_and_no_time_advancement proves one reused core per invocation. Existing production/time paths and C++ files are unchanged.
AC2-3: 12 parameterized independent_discrete_roots cases cover laminar/constant/varying fixed C on uniform/tanh meshes, absent or valid signed-stress forcing, wall/centreline stress and the production-RHS identity. Oracle uses stable rationalized stress inversion and interior distances indexed j-1, never Newton or continuous cell averages.
AC4: smooth_coupled_root_and_central_derivatives covers local and rolled-neighbour feedback on both meshes; independent central differences agree, deliberately frozen coefficients disagree, and a nonlocal matrix entry is nonzero. Bounded clip/abs cases exercise signed shear with honest success/failure checks.
AC5-7: full-step/final-update/convergence-before-stagnation, exact Armijo/backtracking with configurable parameters, 25-trial defaults/limits, unrepresentable probes, immediate nonfinite matrix failure, singular solve/nonfinite direction/slope/nonnegative descent, actual core overflow, skipped nonfinite trial velocities, numerical trial rejection, initial roots, stress-only nonacceptance, identical trials, relative-update stagnation and injected identity failure all pass.
AC8: fresh owned read-only callback inputs, reusable copied outputs, caller/retained arrays unchanged, unaligned/read-only input support, fixed-C >1 allowed/negative rejected, callback [0,1]/native ndarray contracts, exact final coefficient equality, independently owned results and unchanged synthetic frozen weights are tested. Callback exceptions/interrupts at initial/probe/trial/final calls propagate; caller NumPy error policy is preserved around callbacks so FloatingPointError is not masked.
AC9-10: parameterized zero/initial/Jacobian/trial/final work limits, rejected and skipped trial counting, last-accepted diagnostics/coefficients, initial-state preservation, unavailable None diagnostics, trace and counters all pass. Confirmation explicitly uses the exact represented accepted velocity, avoiding scaling-roundtrip changes. Final transport/identity failures retain accepted diagnostics.
AC11: docs/integrated-stress-solver.md lists every shipped control/default, result field/units, scalar trace, roundoff formula and outcome precedence, with executed fixed/frozen usage examples. docs/implement_steady_solver.md links that shipped reference without changing the agreed numerical scope.
AC12 and scope review: 261 focused/regression tests pass; no existing test was changed or loosened. Only the new solver, two new test files, new usage guide and reviewed-spec cross-reference changed. No schema/default/historical artifact/operator/feature changes. No retained-actor assessment, actor comparison, reference-generation experiment or training run was performed. Dense forward differences, finite budgets and nonsmooth/singular failure limitations remain deliberate; physical validation and experimental actor qualification require separate approval.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the separate keyword-only solve_integrated_stress API in python/channel_rans/steady_solver.py with fixed or deterministic flow-dependent C, validated forcing, fully coupled scaled Newton/Armijo steps, production-RHS acceptance/identity checks, exact final callback confirmation, explicit budgets/failures and independently owned accepted-state results. Usage, defaults, units, roundoff allowance and precedence are in docs/integrated-stress-solver.md, linked from the reviewed specification.
Verification: rebuilt the actual Release core, then 261 tests passed (159 new, 102 existing), with zero failures/skips; both documented usage examples, compile checks and tracked/new-file whitespace checks passed. Existing C++ operator, feature/callback implementation, time-advancement API, settings and historical artifacts are unchanged.
Limitations: dense finite differences and finite work budgets; no general convergence, uniqueness, stability, physical-accuracy or learned-actor-robustness claim. No actor comparison, retained-actor assessment, reference-generation experiment or training run was performed. Experimental qualification requires separate approval.
<!-- SECTION:FINAL_SUMMARY:END -->
