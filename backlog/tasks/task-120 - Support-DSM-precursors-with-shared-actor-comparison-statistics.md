---
id: TASK-120
title: Support DSM precursors with shared actor-comparison statistics
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-16 03:41'
updated_date: '2026-11-16 05:57'
labels: []
dependencies: []
references:
  - src/channel_sgs/precursor.py
  - src/channel_sgs/run_storage.py
  - native/adapter/precursor.inc
  - native/include/channel_sgs/solver_collection.inc
documentation:
  - docs/precursor.md
type: feature
ordinal: 118000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to compare ordinary DSM against fixed LOCAL_ACTOR runs using the same precursor settling, measurement windows and statistics. Today precursor preparation and native controls require a neural-network actor, so ordinary DSM cannot use that workflow. DSM must be a first-class model choice, not a dummy actor.

Agreed scope: add solver.sgs_model with LOCAL_ACTOR as the backward-compatible default and DSM as the alternative. DSM uses the existing solver implementation and settings without changing physics, clipping or filtering. It needs no actor files and rejects explicitly supplied actor-only settings. Both models retain the existing single-rank, single-GPU, fixed-timestep CUDA restrictions and learner-free operation. Outputs must identify the selected model and preserve solver input/build provenance.

This feature has TWO DISTINCT STAGES:

Stage 1 — Implementation with development tests. Deliver the configuration, preparation, native integration, shared statistics, validation and documentation changes, supported by development tests. Development tests are not actual solver verification and do not establish physical validity. Completion of this stage is a handoff point, not completion of the entire feature.

Stage 2 — Solver verification. Define the detailed verification procedure only AFTER Stage 1 is implemented and its results are available. At that point agree the solver build, machine/allocation, short-run inputs, checks and evidence with the user before any solver/GPU launch. Record the agreed checks and their results or limitations separately from Stage 1. Do not invent production configurations or assume launch approval now.

Out of scope: production run configuration, new statistics, comparison plotting/reporting, changes to DSM physics, multi-rank support, and claims of flow convergence or scientific validation. Actual comparison runs can be configured after implementation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Stage 1: Existing precursor configurations retain LOCAL_ACTOR behavior by default; explicit DSM selection is supported and invalid model choices fail clearly.
- [x] #2 Stage 1: DSM preparation requires no actor files and generates no dummy actor or snapshot; explicitly supplied actor-only settings are rejected. Existing actor formats and their checks remain supported.
- [x] #3 Stage 1: DSM runs use the existing precursor settling/window lifecycle and shared statistics/diagnostics, with the same sampling timing, cells/bins/reference semantics, output formats and final restart checks as LOCAL_ACTOR.
- [x] #4 Stage 1: Native precursor controls safely support DSM without actor access, including startup, step boundaries and failure handling; learner-free and existing rank/GPU/fixed-DT restrictions remain enforced.
- [x] #5 Stage 1: Prepared inputs, resource accounting, integrity checks and output validation support both models; saved provenance and statistics clearly distinguish DSM from LOCAL_ACTOR and retain actor snapshot identity where applicable.
- [x] #6 Stage 1: Development tests cover DSM preparation, invalid actor/model combinations, native lifecycle and failure paths, window/output validation, and existing LOCAL_ACTOR behavior; test commands, results and limitations are recorded.
- [x] #7 Stage 1: Documentation explains model selection, DSM actor-setting restrictions, shared statistics, compatibility and remaining verification limits; no production run setup is required.
- [x] #8 Stage 2: After implementation, a concrete solver verification scope and evidence requirements are agreed with the user and recorded before any solver/GPU launch, including explicit machine/allocation approval.
- [ ] #9 Stage 2: Execute the agreed solver verification and record evidence for the agreed lifecycle/statistics/diagnostic/restart checks, including failures and limits. Do not label development-test success as solver verification or scientific validation.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Stage 1 only:
1. Add explicit solver.sgs_model selection (LOCAL_ACTOR default, DSM alternative), rejecting explicitly supplied actor-only fields for DSM.
2. Prepare actor-free DSM inputs with model identity, shared collection settings, model-aware reservations and unchanged provenance/integrity checks.
3. Extend native precursor ownership and solver hooks for DSM, preserving lifecycle/sampling and fail-closed restrictions; retain existing actor checks.
4. Add development coverage for preparation, output validation, native startup/boundaries/failures and LOCAL_ACTOR compatibility; run relevant regression checks without solver/GPU launches.
5. Document selection, shared statistics, compatibility and development-test limits. Record Stage 1 evidence and hand off with Stage 2 unstarted; agree machine/allocation and detailed verification separately.

Stage 2, user-approved step 1 only: inspect candidate workstation inputs, actor, current solver/adapter build setup and independent-checker coverage using CPU/file operations. Write an exact proposed build/run plan, including instantaneous cadence 1 and collection cadence 2, two six-step precursor runs (DSM then LOCAL_ACTOR reading DSM restart), finite limits and retained evidence. No rebuild/relink, GPU query or solver launch until separate approval. Workstation GPU 2 is the proposed device, not a reservation.

Stage 2 step 1 inspection complete; proposed build, checker work, two-run inputs/endpoints, limits and evidence are in docs/task120-stage2-plan.md. Await explicit approval for CPU checker implementation/tests and one clean workstation native/solver build (900 s aggregate); GPU query/launch remains separately gated. Proposed SYNC_INTERVAL 5, collection cadence 2, instantaneous cadence 1.

User approved CPU checker implementation/tests and one clean workstation build. Implement precursor instantaneous freeze/check using existing arithmetic with test-first coverage; run CPU regressions. Back up affected binaries/archives/settings, then one clean CUDA/native/solver build with GPUs hidden, -j4 and 900 s aggregate timeout. Retain build identities/logs and report results. No GPU query, native device test, precursor preparation or solver launch.

Approved CPU checker/build step complete with a build blocker. Instantaneous freeze/check implementation and 426 CPU regression tests passed. First clean build attempt: native libraries built; direct executable target failed after cleaning because common libraries were absent. No retry made. Await approval for a second 900 s build using the existing charles_ig_gpu wrapper target (builds core/common then solver). GPU queries, preparation and solver launches remain separately unapproved.

User approved one additional build attempt using existing charles_ig_gpu wrapper (core/common then solver), four workers, 900 s aggregate timeout, same workstation/native profile. Preserve build-01 evidence/backup and write build-02 logs/identities. GPUs hidden; no device query/test, precursor preparation or solver launch. Stop on failure without further retry.

Second separately approved clean build completed successfully: corrected charles_ig_gpu wrapper, four workers, 900 s timeout, exit 0 in 156 s. File-only CUDA/dependency/link/hash checks passed. No source repair, GPU query/device test, precursor preparation or solver launch. Next: assemble exact two-run approval receipt with final code/build pins and obtain separate GPU/preparation/launch approval.

Current user request: stage the proposed two-run solver checks and return before running them. Create exact DSM/LOCAL_ACTOR human inputs and TOMLs plus a launch approval receipt with current source/checker/build/input hashes, finite limits, commands, expected endpoints and stop gates. Use CPU/file-only static validation; do not prepare managed runs, query GPUs, rebuild, execute solver checks or launch solvers. Actor preparation remains conditional on DSM passing and its actual final restart hash/TIME being recorded. Leave Stage 2 criteria unchecked pending explicit launch approval.

User now explicitly approves GPU checks, managed preparation and the staged two-run verification on workstation GPU 2. Execute pinned scope under 600 s campaign timeout plus 10 s cleanup; bounded queries/preparation/checks, 180 s managed runs, unchanged limits and no retries. Stop and return immediately on any unexpected result. Gate B on complete independent A success and actual restart identity; retain approval, commands/statuses, device/build/source identities, output and failure/cleanup evidence.

User confirms GPU 2 is unused and explicitly approves require_idle_gpu=false for both staged scenarios, continuing the same two-run verification. Preserve blocked-attempt evidence and original configurations/pins/executor. Make only the approved idle-policy change in TOMLs and executor preflight; retain capability/free-memory/device identity and all finite limits, independent checks and DSM-to-actor dependency gates. Record a fresh attempt-02 approval/delta receipt and pins derived from the previously validated manifest, execute once under 600 s plus 10 s cleanup, stop on any other unexpected result.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Stage 1 implementation is present: explicit model selection, actor-free DSM preparation/reservations/provenance, native model-aware precursor controls and null-actor failure handling, shared summary/checker model identity, and docs. Added CPU adapter controls harness and DSM preparation/output tests. No solver/GPU build or launch.
Development baseline: .venv/bin/pytest -q tests/test_precursor.py tests/test_precursor_snapshot.py tests/test_precursor_native.py => 130 passed. New DSM tests initially 13 failed (unsupported sgs_model), then passed. Intermediate regression: .venv/bin/pytest -q tests/test_precursor_dsm.py tests/test_precursor_check.py tests/test_precursor_adapter_native.py tests/test_precursor_native.py tests/test_instantaneous_precursor.py tests/test_precursor_snapshot.py tests/test_precursor.py => 199 passed. Final CSV/instantaneous parameterizations added afterward still need execution.
Noticed docs require development tests on default_group/debug-gpu after the local intermediate checks. Added scripts/test-task120-cpu.sh (CPU-only Python/host-C++ tests, no GPU request). Broader regression submission failed: sbatch: error: Batch job submission failed: Unable to contact slurm controller (connect failure). No job started. Await user decision: run remaining CPU-only checks locally or wait for scheduler. Stage 1 criteria not checked pending final regression/review; Stage 2 entirely unstarted. Interim commands/results/limits: docs/task120-stage1.md.

User clarified this is a workstation: local development tests require no allocation; GPUs are selected with CUDA_VISIBLE_DEVICES. Proceeding with CPU-only development tests locally. Broader regression: 393 passed, 2 failed, 1 skipped. Both failures are existing Re950/Re2000 configuration tests requiring unavailable solver launch executable; confirmed HEAD precursor.load_config rejects both with the identical error. Optional cma storage suite skipped because cma is not installed. No solver/GPU launched. Logs: artifacts/task120/local-development.log and local-development.xml.

Stage 1 handoff complete after user approved allocation-free workstation development tests. Final local CPU regression: 406 passed, 1 skipped (optional cma dependency missing), 2 deselected (existing Re950/Re2000 configuration tests require unavailable solver executable). The unfiltered prior run had 393 passed, 2 failed, 1 skipped; loading starting-commit precursor.load_config independently reproduced the same executable-unavailable error for both cases. Final additions cover DSM instantaneous CSV identity and corrupted window step/time/count/duration evidence for both models. Full commands/results/coverage/limits and environment clarification: docs/task120-stage1.md. Logs/XML: artifacts/task120/local-development{,-final}.{log,xml}. git diff --check and bash -n scripts/test-task120-cpu.sh passed.
Stage 1 criteria are supported by CPU/file tests, real host-compiled precursor controls and shared C++ diagnostic writers, manufactured-history arithmetic checks and existing compatibility regressions. The controls harness uses collector/device/IO stand-ins; no actual CUDA sampling, full solver build, solver launch, GPU query/run, restart read by a solver, flow convergence or scientific validity has been established. Native interface requires rebuilding matching solver/adapter. Documentation distinguishes local workstation tests from optional cluster CPU allocation.
Stage 2 remains unstarted: agree build, machine/GPU, short-run inputs, checks and retained evidence before any solver/GPU launch. Keep parent task In Progress; only Stage 1 criteria are complete.

User approved CPU-only inspection and concrete planning for Stage 2. Build and launch approval remain separate. Instantaneous diagnostic cadence changed to 1 to include the single settling step.

CPU/file-only Stage 2 inspection passed for existing level1 mesh/mapping/reference (133120 scored cells, 29 bins), ordinary source restart STEP 2000000/TIME 148.9814086105636, and full CPU load of production-actor.json (ReLU 5-8-8-1). Workstation tools/dependencies exist: CUDA 12.4.99, GCC 8.5.0, CMake 3.26.5, sm_80 profile; existing executable loader trace has no missing dependencies. GPU 2 availability/model/UUID not queried. No configure/build/relink, precursor preparation, solver launch or GPU context. Evidence: artifacts/task120/stage2-inspection/{inspect_inputs.py,inputs.json,toolchain.txt,profile-check.txt,sha256.txt}. Existing task037 instantaneous checker arithmetic is reusable but training ownership assumptions need a precursor extension; not implemented in this inspection. Exact proposal and remaining approvals: docs/task120-stage2-plan.md. Stage 2 acceptance criteria remain unchecked.

User approved CPU checker/tests and one clean workstation build. Added scripts/check_precursor_instantaneous.py and extended check_precursor freeze/check for single-field instantaneous expectations, settling/window identities, cadence/final reasons, numeric bounds, exact repeated globals, field/static-mesh file-set pins and Python helper identities. Test-first red evidence retained; final CPU regression: 426 passed in 54.04 s (artifacts/task120/stage2-checker-regression.log and XML). No GPU context/query/test or solver launch. Clean build attempt under 900 s aggregate timeout exited 2 after 33 s: fresh native configure and both archives passed, vclean passed, direct charles_ig_gpu.exe target failed: No rule to make target ../common/libcommon_d.a. This is the proposed command error; correct existing wrapper target is charles_ig_gpu, but no second attempt is authorized yet. Prior normal executable removed by clean, byte-verified backup retained at artifacts/task120/build-01/before/charles/src/BFM_RL_HC_TEST/charles_ig_gpu.exe (SHA256 unchanged); normal executable path is currently absent. Build logs/source/backup identities under artifacts/task120/build-01; successful native archive hashes retained there. Details, exact regression command, failure and next approval: docs/task120-stage2-preparation.md. Stage 2 criteria remain unchecked; parent remains In Progress.

Additional build approved by user and executed once via artifacts/task120/build-task120-workstation-02.sh under 900 s aggregate timeout, CUDA_VISIBLE_DEVICES empty. Exit 0 after 156 s. Native targets retained their first-attempt hashes; clean common/core and full solver compile/link succeeded using charles_ig_gpu wrapper. New normal executable SHA256 bcbfa3a80a98a7c48e52be7166dafe2bc20c9799ab9aaea9bff59251dd01dd63; matching native archives recorded in artifacts/task120/build-02/built.sha256. File inspection shows sm_80 images and no missing runtime libraries. Two compiler warnings retained (unused variable, NULL-to-double conversion); no source fix or suppression. Hash rechecks passed for new outputs and original backup. First-attempt evidence retained; cumulative build wall 189 s, final accounted build/evidence footprint about 1.18 GiB. Full evidence in artifacts/task120/build-02 and updated docs/task120-stage2-preparation.md. No GPU query/context/device test, precursor preparation or solver launch. Stage 2 solver-verification criteria remain unchecked; launch approval still required.

Launch staging complete for current user request; stopped before execution. Exact DSM and LOCAL_ACTOR human inputs/TOMLs are under artifacts/task120/stage2-inputs/{dsm,actor}; approval receipt, 851 source/checker/build/input file pins and CPU inspection output are under artifacts/task120/stage2-approval. Runbook: docs/task120-stage2-launch.md. Both TOMLs load; human edits match proposal exactly; CPU/file-only inspection confirms source STEP 2000000 and DSM endpoint 2000006. Built executable/archives and checker preparation hashes rechecked successfully. Managed run roots and stage2-results remain absent. Initial staging helper name inspect.py shadowed the Python standard library; renamed stage_inputs.py and static inspection passed. No managed precursor preparation, GPU query/context, solver execution, real-history freeze/check, rebuild or regression rerun. Pending approval: idle/compatible workstation GPU 2, A DSM then B LOCAL_ACTOR, six steps each, one settle and windows [3,2], collection/instantaneous cadence 2/1, SYNC_INTERVAL 5, per-run 180 s/8 GiB host/8 GiB GPU/512 MiB output and 10 s cleanup, campaign 600 s plus 10 s cleanup/2 GiB new evidence. B preparation remains gated on all A checks passing and a supplemental receipt pinning A actual restart path/hash/STEP/TIME. Runbook is operator-gated, not an executed automated campaign. Stage 2 criteria remain unchecked; task stays In Progress.

User explicitly approved staged GPU checks/preparation/two-run verification and required return on unexpected results. Executed campaign once under outer 600 s timeout plus 10 s forced cleanup; stopped at GPU idle preflight after 1.32 s, exit 1. All 851 staged pins and solver/archive build pins passed. GPU 2 is NVIDIA A100-PCIE-40GB, compute capability 8.0, UUID GPU-3d54fdf1-0815-750f-57d7-570994eee6f5. Existing require_idle_gpu rejected reported 123 MiB usage at 0% utilization (idle ceiling 64 MiB); retained compute-process query listed no processes. Cause of memory usage is unknown; empty process listing does not override guard. No managed preparation, solver launch, restart reuse, history freeze/check, retry, other-device selection, process termination, guard/input change or rebuild occurred. Evidence: artifacts/task120/stage2-results (approval, pin checks, GPU/process outputs/statuses, campaign.json), artifacts/task120/stage2-campaign-driver.log and stage2-campaign-status.txt. Explanation: docs/task120-stage2-verification-attempt.md. Both managed run roots remain absent; task stays In Progress. Returning to user before any further GPU query or launch; preserve blocked attempt evidence.

User explicitly approved require_idle_gpu=false after personally confirming GPU 2 unused. Preserved blocked attempt/original TOMLs; derived attempt-02 receipt proving only the two approved idle-policy changes among original pins. Retained device/compatibility/free-memory and finite guards. Attempt 02 ran once under 600 s + 10 s outer timeout, exit 0, 121.79 s, 178179446 accounted bytes. Both DSM 2000000->2000006 and LOCAL_ACTOR 2000006->2000012 completed, solver exits 0, owned cleanup stopped without escalation. Each independent freeze/check passed two windows, 87 collection rows/3 readouts, 174 instantaneous rows/6 readouts with unchanged bounds. A final actual restart TIME 148.98170861056352/hash pinned before B preparation; B actual readSles path/STEP/TIME and six-step advance confirmed in solver log. B final TIME 148.98200861056344. All 853 attempt-02 pins passed before/between/after. No solver/checker source or physics change/rebuild/retry. IMPORTANT: post-run log review found an OpenFabrics initialization warning (mlx5_0 on tifa) in both solver logs; discovered after the two-run sequence, so it did not halt before B. Both runs also emit restored-PI-history provenance warning. No warning suppression or MPI fix attempted. Returning to user with warnings; task remains In Progress and criterion 9 left unchecked pending review. Full results/limits: docs/task120-stage2-results.md; evidence: artifacts/task120/stage2-{approval-02,results-02}, campaign-02 driver/status, both managed run roots. Stage 2 bounded solver checks passed, not scientific validity or long-run/trajectory validation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Stage 1 only: implemented first-class DSM precursors without actors, preserving default LOCAL_ACTOR behavior and shared lifecycle/statistics/diagnostics. Added model-aware native controls, provenance/resources/output checks, development tests and documentation. Final CPU development regression: 406 passed, 1 optional-dependency skip, 2 existing unavailable-executable cases excluded after confirming identical baseline failure. See docs/task120-stage1.md for commands and limits. Stage 2 is not started; task remains In Progress pending an agreed solver verification scope and explicit launch approval.
<!-- SECTION:FINAL_SUMMARY:END -->
