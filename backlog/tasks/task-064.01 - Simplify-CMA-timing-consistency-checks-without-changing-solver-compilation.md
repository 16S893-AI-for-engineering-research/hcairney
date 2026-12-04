---
id: TASK-064.01
title: Simplify CMA timing checks and restore pre-TASK-064 solver compiler settings
status: Done
assignee:
  - '@pi'
created_date: '2026-11-08 20:54'
updated_date: '2026-11-08 21:41'
labels:
  - cma
dependencies: []
references:
  - src/channel_sgs/cma_timing.py
  - src/channel_sgs/cma_exchange.py
  - native/include/channel_sgs/cma_configuration.hpp
  - native/include/channel_sgs/solver_cma.inc
  - native/include/channel_sgs/cma_adapter.h
  - native/adapter/cma.cpp
  - charles/src/BFM_RL_HC_TEST/Makefile
  - charles/src/BFM_RL_HC_TEST/cti_solver_ig_gpu.cu
documentation:
  - docs/cma-native-worker.md
  - docs/cma-exchange.md
  - docs/build-charles.md
parent_task_id: TASK-064
type: enhancement
ordinal: 73000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User-approved follow-up to TASK-064: its compiler-qualified RK rounding bounds are more complicated and intrusive than the intended safeguard. Trust the existing solver to advance using its independently verified configured fixed DT; validate exact accounting and check reported physical time for consistency, rather than independently qualifying numerical integration or compiler arithmetic. This deliberately supersedes the RK-specific timing-bound, assignment timing-preflight and timing-only compiler-qualification requirements in TASK-064, including acceptance criterion 10 and the agreed timing-bound replacement notes. It does not weaken other CMA contracts or reopen unrelated solver refactoring.

The agreed tolerance is an internal, documented absolute tolerance of 0.01 * DT, with no new user setting, no total-time-relative allowance and no automatic widening. The user has confirmed the existing candidate-boundary behavior: prepare the next RHS with the current candidate before waiting; preserve that prepared work across waits and installation of the next candidate, without forced refresh.

Verification must rerun the full TASK-064 final Stage B host and GPU regression selection, plus new or revised timing tests, and isolated native/canonical build checks. The historical baseline is 719 host and 181 GPU checks, with 46 mandatory device/bridge/collector checks included in those 181; these counts identify prior evidence, not immutable targets after replacing obsolete timing tests. Use docs/cma-native-worker.md, Stage B reproduction and evidence, as the suite reference. GPU execution is required, not compile-only or skipped evidence. This task records future work only; no implementation or real solver execution is authorized by its creation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The configured worker DT is independently checked against the actual solver fixed DT; nonfinite or nonpositive DT and variable-timestep operation are rejected. Existing non-timing mode, deployment, geometry, snapshot and installation validation remains strict.
- [x] #2 Warmup and collection step counts, collection sample counts, candidate identities and shared evaluation boundaries remain exact; missing or extra steps/samples and inconsistent boundary identities fail rather than being tolerated by timestamp checks.
- [x] #3 Warmup and collection timestamps are checked separately using abs(reported_end_time - (validated_start_time + number_of_steps * DT)) <= 0.01 * DT. Collection-start time is validated before it is used as the collection origin. Timestamp discrepancies outside the tolerance are hard failures.
- [x] #4 Collector duration is checked against collection_steps * DT using the same absolute 0.01 * DT tolerance; sample counts remain exact and collector sampling/accumulation behavior is unchanged.
- [x] #5 Nonfinite reported timestamps or duration and positive-step intervals whose reported endpoint does not advance are rejected. The tolerance is internal and documented, is not relative to total simulation time, and is never automatically widened for long intervals or large restart timestamps.
- [x] #6 CMA no longer derives or evaluates RK-coefficient-specific timing bounds or assignment timing preflights. RK identity/coefficient matching, compiler-version restrictions and floating-point arithmetic attestations required solely for the old timing bound are removed from runtime/configuration/protocol requirements, with all producers, consumers and fixtures updated consistently.
- [x] #7 The CMA-added host -fno-fast-math/-ffp-contract=off flags and CHANNEL_SGS_CMA_HOST_STRICT requirement are removed. Existing CharLES compiler settings and numerical advancement, RK coefficients, stage-time update, speculative RHS preparation, candidate installation ordering and no-refresh behavior remain unchanged.
- [x] #8 Tests cover accepted rounding differences, equality at and rejection beyond the tolerance boundary, wrong timestamps/duration, exact count and identity failures, invalid values, both existing RK schemes, and representative timesteps, evaluation lengths and restart times. Legitimate rounding discrepancies exceeding 0.01 * DT are reported for user review rather than silently widening the tolerance. Obsolete arithmetic-qualification tests are replaced, not retained as contradictory requirements.
- [x] #9 Isolated native-library and canonical CharLES build checks pass with the restored compiler settings in the cma-development worktree. Follow docs/build-charles.md and explicitly set CHANNEL_SGS_ROOT and CHANNEL_SGS_BUILD to development paths on solver build commands; preserve the original checkout, active runs and shared environment.
- [x] #10 The full TASK-064 final Stage B regression selection documented in docs/cma-native-worker.md passes, including all selected host checks and actual allocated supported-GPU execution of the concrete CMA device/session and C bridge fixtures, collector suite, native GPU and collection bridge suites. Configure all required executable environment variables; no unavailable or skipped required device check counts as success. Unavailable hardware/runtime is a completion blocker, and obsolete timing-test replacements and changed test counts are explained.
- [x] #11 Documentation and retained evidence describe the simpler trust-based contract, fixed tolerance, superseded guarantees and limitations; record exact build/test commands, suite membership, results, logs, toolchain/GPU details and executable identities. Do not present fixtures as real-flow or scientific qualification, and do not run real CharLES simulations without separate explicit approval.
- [x] #12 The original initIgGpu() and runIgGpu() function names and bodies are restored without Impl functions or forwarding wrappers. Exception cleanup is provided by a C++11-compatible scope guard defined in native/include/channel_sgs/solver_cma.inc, with one declaration near the start of each function; avoid large try/catch blocks, unrelated solver refactoring and bulk whitespace changes.
- [x] #13 During C++ exception unwinding, the guard reports failure when a CMA owner exists and releases CMA resources without throwing, suppressing or replacing the original exception. Normal completion and normal early returns, including controller-directed startup stop, do not trigger failure or guard cleanup. The explicit end-of-run exhaustion check and existing finalization handling remain, including safe finalization after guard cleanup. Guard support stays in the solver-side integration helper; no new separately compiled native-library responsibility is introduced.
- [x] #14 Verification covers guard behavior for exceptions before and after CMA owner creation, propagation of the original exception, normal completion, initial controller stop, premature exhaustion and finalization after guard cleanup. These checks accompany the full required TASK-064 host/GPU suite. Documentation states that exception unwinding is covered, but forced termination, MPI_Abort and fatal signals are not; this limitation already exists with the replaced catch-all wrappers and is not a regression.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Replace RK-derived timing bounds/preflight with internal absolute 0.01*DT checks; preserve exact counts, identities and separate validated interval origins. Add test-first boundary/invalid-input coverage.
2. Remove timing-only RK/arithmetic metadata and compiler restrictions across native configuration, C bridge, protocol and fixtures; retain independent actual fixed-DT and all other validation.
3. Restore original initIgGpu/runIgGpu bodies with a C++11 solver-side exception-unwinding guard, retaining explicit exhaustion/finalization and no-refresh ordering; add executable guard and source-preservation tests.
4. Run isolated clean native/canonical builds with explicit development paths, then full documented Stage B host and allocated supported-GPU selections plus revised timing/guard tests. Retain commands, logs, toolchain and hashes.
5. Document superseded guarantees and limitations, review each acceptance criterion against evidence, and report any timing discrepancy or verification blocker without widening tolerance. No real solver runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Timing simplification, protocol/configuration/C bridge field removals, restored solver flags and solver-side C++11 unwinding guard are implemented. Focused job 6194643: 157 passed (31.63s), no skips, including host/nvcc stage fixtures and guard modes. Initial clean build 6194649 exposed one stale fixture weights reference; replaced with synthetic fixed-DT endpoint, consistent with other fixtures. Dependent unstarted GPU job 6194652 cancelled; clean build rerun 6194675 submitted. Full regression/build evidence pending; no real solver execution.

Completed TASK-064.01 within approved scope. Fixed absolute 0.01*DT timing consistency checks replace all RK-derived bounds and assignment timing preflight; counts, identities and separate validated origins remain exact. Removed timing-only RK/arithmetic metadata throughout native configuration, registration, C bridge and fixtures; restored pre-TASK-064 canonical host compiler settings without altering pre-existing native strict flags or solver numerical/RHS/install behavior. Restored initIgGpu/runIgGpu bodies with one solver-side C++11 FailureGuard per function; guard failure reporting/cleanup cannot replace the original unwinding exception, and normal returns retain ordinary finalization. Final clean isolated build 6194675 passed native libraries, all required fixture binaries and both canonical RK variants. Final allocated V100 job 6194683 exit0: mandatory46 passed/no skips (9.87s), full GPU181 passed/no skips (29.99s), host741 passed/no skips (320.65s), 922 distinct regressions. Host count719->741 is explained by timing replacements (+13), configuration replacements (-11), exchange additions (+12), solver-wiring (+1), guard (+7); GPU selection unchanged. CUDA12.9.41/GCC13.3/OpenMPI4.1.8/sm_70, d-7-5-1 V100 UUID GPU-af0a01fe-fd4e-0ebe-1d1e-22a5448c6189. Representative timing cases passed; intentionally extreme t0=1e15/DT=.001 stalls and differs by10 against tolerance1e-5, retained and reported for review with no widening. Exact commands, suite membership, logs, XML, native report and hashes: docs/cma-native-worker.md TASK-064.01 section and build/task064-01/. Initial stale fixture build error and cancelled unstarted dependent jobs are documented. No real solver execution, original checkout/active-run changes, shared-environment changes or follow-up task work. Evidence is fixture/regression/build scope only, not real-flow/scientific qualification; forced termination/MPI_Abort/fatal signals remain outside C++ unwinding coverage.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
created: 2026-11-08 21:07
---
User-approved scope addition: replace the initIgGpuImpl/runIgGpuImpl forwarding-wrapper arrangement with the small solver-side failure guard described in acceptance criteria 12-14. This is the only additional solver refactoring authorized by this task; the timing simplification and mandatory build/host/GPU verification requirements remain unchanged. Specification update only: task stays To Do; no implementation, build or solver run performed.
---

created: 2026-11-08 21:20
---
User-confirmed clarification: the solver compilation baseline is the compiler settings that existed before TASK-064 was implemented, not the current post-TASK-064 settings. Remove the timing-only compiler flags and qualification restrictions introduced by TASK-064, as required by acceptance criteria 6-7; preserve the pre-existing CharLES compiler settings and numerical advancement. Title updated to make that baseline explicit. Specification clarification only: task remains To Do; no implementation, builds or solver execution authorized or performed.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented fixed absolute 0.01*DT timing consistency checks while retaining exact counts/identities, independent actual fixed-DT verification and unchanged solver/collector advancement. Removed timing-only RK/compiler qualification and restored pre-TASK-064 CharLES settings. Replaced init/run wrappers with a C++11 solver-side unwinding guard and safe finalization. Clean native/canonical builds (both RK variants) passed; full Stage B selection passed as 741 host and 181 actual supported-GPU checks, including mandatory46, all without skips. Documentation, count changes, limitations, commands/logs/XML/toolchain/executable hashes retained in docs/cma-native-worker.md and build/task064-01/. No real solver runs or scientific qualification.
<!-- SECTION:FINAL_SUMMARY:END -->
