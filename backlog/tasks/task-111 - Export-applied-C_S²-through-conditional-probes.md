---
id: TASK-111
title: Export applied C_S² through conditional probes
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-15 07:03'
updated_date: '2026-11-15 19:11'
labels: []
dependencies: []
references:
  - native/adapter/adapter.cpp
  - native/adapter/cma.cpp
  - native/src/cma_device.cpp
  - native/include/channel_sgs/evaluator.hpp
  - charles/src/BFM_RL_HC_TEST/cti_solver_ig.cpp
  - charles/src/BFM_RL_HC_TEST/cti_solver_ig_gpu.cu
  - configs/cma_Re550_level0_11bins_magnitude_sigma3em1_warmup250k/charles_ig.in
  - tests/test_plot_cma_training_stress_profiles.py
  - docs/cs2-applied.md
  - docs/task111-stage1.md
  - docs/task111-stage2.md
  - scripts/slurm-task111-verification.sh
type: feature
ordinal: 109000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The existing stress conditional probe records averaged SGS viscosity and shear stress, which cannot uniquely recover the applied C_S² because strain information, correlations, and viscosity-cap information are lost. Expose the actual clipped policy coefficient as a probe-readable cell field named cs2_applied for ordinary LOCAL_ACTOR and CMA evaluation. Its meaning is the direct C_S² used to form viscosity, after action clipping and before the viscosity cap; it is not squared again and is not reconstructed from mu_sgs.

Deliver this task in two stages:

Stage 1 — implementation and small tests. Add the field and its native/solver integration, document probe usage, and verify with focused CPU and GPU tests without advancing a real flow simulation. Preserve existing inference, clipping, viscosity, and failure behavior. Complete this stage before agreeing the real-solver experiment.

Stage 2 — real solver verification with exactly two short matched runs, one without coefficient export and one with export. Verify conditional-probe output and unchanged existing numerical results. The case, policy, sampling schedule, step counts, resource limits, comparison fields/tolerances, and launch commands will be decided with the user after Stage 1 is in place. Do not launch Stage 2 before that agreement.

All testing, including CPU-only development tests, GPU tests, and both solver checks, must execute inside Slurm allocations on the debug-gpu partition. Do not run tests on login nodes or another partition. This task records future work only; creation does not authorize solver runs.

Relevant source locations are starting points for implementation research, not a frozen implementation plan. Existing DSM-only c_smag is not a substitute for the LOCAL_ACTOR coefficient. Coefficient plotting, raw pre-clipping network-output export, second-moment export, and viscosity-cap-fraction diagnostics are outside the required scope.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Stage 1: cs2_applied is a registered conditional-probe-readable cell field for ordinary LOCAL_ACTOR and CMA, containing the directly clipped C_S² before the viscosity cap, with documented semantics and example probe syntax.
- [x] #2 Stage 1: Exported coefficients come from the evaluation that produced sampled mu_sgs; export requires no additional policy evaluation and handles evaluator batch-buffer reuse, field lifetime, host/device synchronization, and evaluation failures safely.
- [x] #3 Stage 1: Focused small tests cover known clipped outputs, multiple evaluator batches, ordinary actor and CMA paths, viscosity-cap independence, and unchanged behavior when export is not requested; GPU copying is exercised on an actual GPU without a real flow simulation.
- [ ] #4 Both stages: Every test execution, including CPU-only tests during development, runs in a Slurm debug-gpu allocation, with allocation IDs, commands, and results recorded.
- [ ] #5 Stage 2 gate: Stage 1 results are recorded before the user agrees the exact two-run solver experiment and its budgets, comparison rules, and launch commands; no solver-check run occurs before that agreement.
- [ ] #6 Stage 2: Exactly two approved short matched solver runs, without and with export, demonstrate that CONDITIONAL_PROBE reads cs2_applied, samples current values, and produces expected collection-window bin averages for a known policy.
- [ ] #7 Stage 2: Comparisons between the two runs meet the pre-agreed unchanged-flow and existing-stress checks; preserve run inputs, build identities, logs, and comparison results, and document any limitations.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Stage 1 only; Stage 2 remains gated on a later explicit agreement.
1. Add an optional caller-owned device destination for clipped coefficients to ordinary actor and CMA apply calls, keeping existing entry points unchanged. Copy each evaluated batch on its stream before buffer reuse; retain the existing all-batch failure boundary.
2. Add opt-in LOCAL_CS2_APPLIED solver field registration, device lifetime, and host synchronization alongside mu_sgs; document semantics and conditional-probe syntax.
3. Extend focused native fixtures for clipped outputs, batch reuse, cap independence, disabled export and failures, plus CPU source integration checks. Build and execute all checks only in bounded debug-gpu allocations, recording commands, job IDs and results. No real flow simulation.
4. Record Stage 1 evidence and ask the user to agree Stage 2 case, policy, schedule, budgets, comparisons and exact two launch commands.

Stage 2 setup approved; stop before solver submission. Prepare ordinary LOCAL_ACTOR cell_relu_5_8_8_1 constant Cs2=0.125 using TASK-097 Re550 level0 mesh/restart read-only. Two sequential matched seven-step runs, dt=0.000125; sample every step, weight only steps 3–7, write step 7. Export-off/on pair; compare populated coefficient bins against 0.125 within file precision and require exact existing stress/numerical flow agreement. Proposed solver allocation debug-gpu, one GPU, four CPUs, 16 GiB, ten minutes. Preserve identities/inputs/logs; stop on failure, no automatic reruns. Prepare exact commands and return to user before launching.

User approved solver launch. Submit the prepared, unchanged scripts/slurm-task111-verification.sh once; monitor the bounded sequential off/on pair, retain results and scheduler evidence, and stop without reruns on failure.

User approved startup-order repair, regression checks and rebuild/relink only. Inspect GPU-support validation at field registration; add a regression that rejects reliance on the late initIg flag, fix at the correct startup boundary, execute checks only in debug-gpu, rebuild/relink with the shared pinned toolchain. Return before any solver relaunch; preserve failed pair and do not regenerate or submit it.

User explicitly approved preparation and launch of one fresh replacement off/on pair after startup repair. Preserve runs/task111-stage2 and its failed outputs. Use runs/task111-stage2-repaired with rebuilt solver SHA256 e63e045035f21617ac4b07d9a959872053be38bbb71c3005864627f41dda9701; keep constant actor, seven-step schedule, fixed comparison rules and resource limits unchanged. CPU-only debug-gpu setup/checks followed by one GPU debug-gpu submission, exactly two sequential replacement solver invocations; no automatic retries. Record outcomes and remaining limitations.

User approved initialization repair and rebuild/relink only. Add a regression for host coefficient initialization before the registered-data check, initialize the optional owned-cell field at initIgDataFinish before the first GPU evaluation, and run focused checks only in debug-gpu. Clean rebuild/relink with the pinned shared toolchain and record hashes/link checks. Preserve both failed experiment directories; do not prepare or launch another solver pair.

User approved fresh solver-check setup only, explicitly return before launch. Preserve both previous experiment directories and archive current setup/launch/checker scripts. Prepare runs/task111-stage2-initialized with solver SHA256 6f8ae78ca0098dcd384b9825d83da90fe579a38f363b42a21eafad38ea145c47. Keep constant actor Cs2=0.125, seven-step schedule, original mesh/restart, exact comparisons and resource limits unchanged. Run CPU-only setup/checker tests and identity checks in debug-gpu, record evidence and proposed submission command; do not submit the solver script.

User explicitly approved launching the prepared initialized pair and closing Task111 if all checks pass. Submit scripts/slurm-task111-verification.sh once, monitor the bounded off/on pair, preserve outputs and scheduler evidence, and stop without retries on failure. If successful, review all acceptance criteria against Stage1 and Stage2 evidence, document limitations and results, then close the task.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Stage 1 implementation in place: optional caller-owned device coefficient export for actor/CMA, per-batch same-stream copies, unchanged sticky finish boundary, opt-in LOCAL_CS2_APPLIED registration/allocation/host sync/cleanup. Added focused synthetic GPU checks and docs/cs2-applied.md. No solver execution.
All test executions so far used debug-gpu, one node/task, four CPUs, 16 GiB, one Volta GPU, 20 min ceiling, command sbatch --parsable --output=slurm_logs/task111-%j.out scripts/test-task111.sh <test paths>. Job 6257818: intended red test, 2 missing cs2_applied failures. Job 6257863: 151 passed, 4 failed (new fixture missing snapshot provenance arguments; existing C++ source check missing JSON include environment). Job 6257879: 152 passed, 3 failed (new fixture attempted overwrite of its template snapshot). Fixed test setup only; production GPU checks passing in both latter jobs. Job 6257873 was dependency-blocked and cancelled before execution. Full rerun submitted as 6257894. Stage 2 still gated.

Job 6257894 COMPLETED: all 155 focused CPU/GPU checks passed in 29.04 s on d-7-1-1. Exact test selection: tests/test_cma_device_native.py tests/test_native_local.py tests/test_native_gpu.py tests/test_cs2_applied_wiring.py tests/test_cma_solver_wiring.py. Scheduler accounting confirms every test job used debug-gpu.
Build-only job 6257895 failed before compilation because its fresh native build lacked the shared toolchain profile stamp; fixed build script to use scripts/configure_native.py before compiling. No solver was executed.

Build-only job 6257913 correctly refused the initial native cache because it had inherited the Conda C++ compiler rather than the solver-pinned compiler. No compilation or solver execution occurred. Updated both Stage 1 scripts to source the pinned TXE1 environment and use scripts/configure_native.py with a fresh build/task111-pinned directory. Repeating all 155 CPU/GPU tests under the shared solver toolchain as job 6257916 before the solver build.

Pinned-toolchain rerun 6257916 COMPLETED on debug-gpu/d-7-1-1: 155 passed in 28.86 s. Shared-profile build-only allocation 6257919 is now compiling this worktree solver; no solver execution. Authoritative native build directory: build/task111-pinned.

Stage 1 handoff: pinned GPU/CPU allocation 6257916 passed all 155 checks (28.86 s); clean solver build allocation 6257919 COMPLETED, exit 0 (1:59), on debug-gpu/d-7-1-2. Solver compiled and linked, shared libraries resolved, hashes/logs saved in artifacts/task111/build-6257919/. No solver executable was invoked. Full evidence and all development failures/commands are recorded in docs/task111-stage1.md and artifacts/task111/accounting.txt. Usage: docs/cs2-applied.md; add LOCAL_CS2_APPLIED and VARS cs2_applied.
AC2/AC3 checked against native GPU and CPU integration evidence. AC1 implementation and documentation are in place, but its actual conditional-probe readability claim is deliberately left unchecked pending Stage 2 rather than inferred from source-only checks. AC4 is satisfied for all Stage 1 executions; remains unchecked because it also covers future Stage 2 runs. No Stage 2 run has occurred. Task stays In Progress pending user agreement on the exact two-run experiment and its budgets, comparisons and launch commands.

Stage 2 setup only, per user instruction to return before launching. Agreed ordinary LOCAL_ACTOR cell_relu_5_8_8_1 constant Cs2=0.125; generated runs/task111-stage2/{off,on}/charles_ig.in, constant.dpg, deployment.json and manifest.json. Seven steps at dt=0.000125; sample each step with volume weights only for steps3–7 and write at7. Read-only mesh/restart hashes match TASK-097. Only input differences are LOCAL_CS2_APPLIED and appended cs2_applied. Uses Stage1 solver SHA256 dbe82e2da8e6bbe222bb98fe864bce50935e194b521f7537af759c906da220a9, no rebuild. Added preparation/checker module, eight synthetic checker tests, CPU-only setup script, and bounded scripts/slurm-task111-verification.sh. Fixed comparison rules: exact all seven numerical restart record pairs and all existing stress/bin columns; coefficient mean/min/max 0.125 within5e-9 (8-significant-digit output). Constant test deliberately does not establish timestep freshness, accepted by user. CPU-only debug-gpu job6258382: intended missing-module red, exit2. CPU-only setup job6258393 COMPLETED exit0 on d-7-1-2 in1:31, four CPUs/16GiB/no GPU, eight tests passed in0.23s; generated inputs, verified policy parameters/all pinned hashes, bash syntax passed. No test ran on login node. Evidence slurm_logs/task111-setup-{red-6258382,6258393}.out, artifacts/task111/stage2-setup-6258393.xml and stage2-manifest-6258393.sha256. Exact experiment/commands/limitations in docs/task111-stage2.md. Proposed submission sbatch --parsable scripts/slurm-task111-verification.sh: one debug-gpu Volta GPU,4CPUs,16GiB,10min; sequential off/on mpirun -np1 invocations each capped200s plus15s kill grace. Exclusive execution directory prevents accidental repeat; no automatic retries. SOLVER SCRIPT NOT SUBMITTED; no solver or GPU execution. Await explicit launch approval.

User explicitly authorized the prepared solver check. Launch authorization covers exactly the documented two sequential seven-step runs and fixed debug-gpu limits/comparison rules.

Approved solver pair submitted once with sbatch --parsable scripts/slurm-task111-verification.sh as job6258464. FAILED exit255 on debug-gpu/d-7-1-1 after8s, four CPUs/16GiB/one Volta GPU, ten-minute cap. Export-off ran 03:37:44–03:37:49 EST, completed seven steps and wrote seven SLES files plus stress.00000007.cp. Export-on started03:37:49 and failed before flow advancement: LOCAL_CS2_APPLIED requires the CUDA GPU executable. Same pinned GPU executable used for both runs. Read-only diagnosis: cti_solver_ig.cpp registration checks b_defer_rl_smag_to_gpu in parseIg(), but charles_ig.cu sets that flag only after parseIg()/parseIgGpu(), immediately before initIg(); hence false rejection during GPU startup. No code fix, build, extra solver launch or retry performed. Pair comparisons did not execute; cs2_applied probe readability remains unqualified. Evidence runs/task111-stage2/{off,on}/solver.log, execution/allocation.log, slurm_logs/task111-verify-6258464.{out,err}, artifacts/task111/stage2-accounting-6258464.txt. Task remains In Progress; report blocker and seek approval before repair/rebuild/new run scope.

Startup-order repair implemented: removed the late b_defer_rl_smag_to_gpu check from parseIg() field registration; added LOCAL_CS2_APPLIED rejection to the existing entry-point guard for builds lacking BUILD_CUDA or CHANNEL_SGS_LOCAL. GPU/local builds register the field normally; SGS_MODEL validation unchanged. Added real-preprocessor coverage of entry-point guards for CPU, CPU+local, HIP+local, CUDA without local, and CUDA+local, plus regression forbidding reliance on the late flag during registration. All tests remain inside CPU-only debug-gpu allocations:6258515 intended red (5 failed/3 passed);6258520 had21 passed/1 failed due to omitted JSON include/compiler environment;6258526 shell wrapper rejected pipefail before tests (no tests executed). Replaced wrapper with reproducible Bash scripts/check-task111-startup.sh sourcing the shared toolchain/include settings. Job6258535 COMPLETED on d-7-1-2,22 passed in2.05s (elapsed3s),4CPUs/16GiB/no GPU. Dependency-blocked build jobs6258524/6258527 cancelled without execution. Approved build-only job6258536 is clean-building/relinking using scripts/build-task111.sh,4CPUs/16GiB/no GPU/30min on debug-gpu. No solver execution or input regeneration; failed pair preserved. Will return before any solver relaunch.

Repair/rebuild handoff: clean build/relink job6258536 COMPLETED exit0 on debug-gpu/d-7-1-2 in1:59,4CPUs/16GiB/no GPU/30min cap. Native libraries and canonical solver compiled/linked; ldd reports no missing shared libraries. Native library SHA256 values unchanged. Rebuilt solver SHA256 e63e045035f21617ac4b07d9a959872053be38bbb71c3005864627f41dda9701. Evidence artifacts/task111/build-6258536/{sha256.txt,ldd.txt,build.log,...}, artifacts/task111/startup-6258535.xml (22 passed), artifacts/task111/startup-repair-accounting.txt, slurm_logs/task111-build-6258536.out. Updated docs/task111-stage2.md with repair, test failures/environment corrections, exact successful commands and build result. git diff --check passes. NO SOLVER INVOCATION after repair; no GPU execution, no failed-pair regeneration. Original run inputs/manifest/logs preserved; old manifest intentionally remains bound to failed-run executable. Another solver attempt requires separately agreed replacement-pair setup and launch scope. Returning to user before relaunch as requested; task remains In Progress.

User authorized two replacement runs in addition to the retained failed original attempt, superseding the original total-two-attempt limit only for this replacement pair. No further retries authorized.

Fresh replacement pair explicitly approved by user, prepared at runs/task111-stage2-repaired using rebuilt solver e63e045035f21617ac4b07d9a959872053be38bbb71c3005864627f41dda9701. Preserved original failed directory and copied original preparation/launch/checker files to artifacts/task111/original-launch-scripts/. Only pin/path updates; actor, schedule, rules and limits unchanged. CPU-only debug-gpu setup6258574 COMPLETED exit0 on d-7-1-2 in3s:8 checker tests passed, policy/manifest verification and shell syntax passed. Submitted once: sbatch --parsable --dependency=afterok:6258574 scripts/slurm-task111-verification.sh, job6258575. FAILED exit255 on debug-gpu/d-7-1-1 in12s,4CPUs/16GiB/one Volta GPU/10min cap. Off ran03:53:18–03:53:23 EST and completed7steps. On began03:53:23, passed repaired guard and registered/allocated CS2_APPLIED, then stopped before flow advancement: checkRegisteredData() failed: cv DN CS2_APPLIED has uninitialized values. Field lacks host initialization before the startup registered-data check, which precedes its first GPU population. No on restart or coefficient-probe outputs; pair checker not reached. No production code change or further retry. Evidence runs/task111-stage2-repaired/{off,on}/solver.log and execution/allocation.log, slurm_logs/task111-verify-6258575.{out,err}, artifacts/task111/replacement-accounting-6258575.txt. Task remains In Progress; report second startup blocker and seek approval before repair/rebuild or any additional solver launch.

Initialization repair approved by user, with no solver relaunch. Added regression extracting and executing the actual host initialization block with sentinel-filled cells, disabled export and an empty partition. Red CPU-only debug-gpu job6261701 failed as intended (1 failed/22 passed). Initialized optional cs2_applied host cells to zero in initIgDataFinish before SGS setup, matching the deferred zero-viscosity startup state and leaving normal GPU evaluation/export unchanged. Green CPU-only debug-gpu job6261702 COMPLETED exit0 on d-7-5-1:23 passed in1.96s,4CPUs/16GiB/5min cap/no GPU. Commands: sbatch --parsable scripts/check-task111-startup.sh (both checks). Clean build/relink submitted with sbatch --parsable --dependency=afterok:6261702 --output=slurm_logs/task111-build-%j.out scripts/build-task111.sh as6261703. No solver invocation, no input regeneration; both failed experiment directories preserved.

Initialization repair rebuild/relink handoff: job6261703 COMPLETED exit0 on debug-gpu/d-7-5-1 in2:02,4CPUs/16GiB/no GPU/30min cap. Canonical executable charles/src/BFM_RL_HC_TEST/charles_ig_gpu.exe rebuilt and linked with pinned shared toolchain; ldd reports no missing libraries. Solver SHA256 6f8ae78ca0098dcd384b9825d83da90fe579a38f363b42a21eafad38ea145c47; native library hashes unchanged. Evidence artifacts/task111/build-6261703/, artifacts/task111/initialization-repair-accounting.txt, slurm_logs/task111-build-6261703.out. Updated docs/cs2-applied.md and docs/task111-stage2.md with startup semantics, exact commands, regression and build results. No solver invocation or GPU execution; both failed pairs and manifests preserved. Real probe/flow acceptance criteria remain unproven, so task remains In Progress. Returning after repair/rebuild as requested; no further solver launch authorized.

Fresh setup only completed as requested; NO solver submission. Prepared runs/task111-stage2-initialized/{off,on} with rebuilt solver SHA256 6f8ae78ca0098dcd384b9825d83da90fe579a38f363b42a21eafad38ea145c47. Both failed directories preserved; previous setup/launch/checker files archived at artifacts/task111/pre-initialization-launch-scripts/. Same constant actor0.125, mesh/restart, seven-step dt0.000125 schedule, collection3–7, exact flow/stress rules and coefficient tolerance5e-9. CPU-only debug-gpu setup6261715 COMPLETED exit0 on d-7-5-1 in1:01,4CPUs/16GiB/no GPU/5min cap:8 tests passed in0.09s, policy/manifest identities verified, launch script syntax passed. Command sbatch --parsable scripts/prepare-task111-stage2.sh. Evidence slurm_logs/task111-setup-6261715.out, artifacts/task111/stage2-setup-6261715.xml, stage2-manifest-6261715.sha256, initialized-setup-accounting-6261715.txt. Updated docs/task111-stage2.md. Proposed launch sbatch --parsable scripts/slurm-task111-verification.sh remains NOT SUBMITTED; same one Volta GPU/4CPUs/16GiB/10min, sequential off/on with200s per invocation+15s kill grace, stop on failure/no retries. Returning before launch; await explicit authorization.

Launch authorization received for the prepared runs/task111-stage2-initialized pair. No input, build or comparison-rule changes authorized or needed.
<!-- SECTION:NOTES:END -->
