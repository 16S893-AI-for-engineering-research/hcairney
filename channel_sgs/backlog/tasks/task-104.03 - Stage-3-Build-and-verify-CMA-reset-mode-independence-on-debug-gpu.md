---
id: TASK-104.03
title: 'Stage 3: Build and verify fresh-process CMA lifecycle on debug-gpu'
status: Done
assignee:
  - '@pi'
created_date: '2026-11-14 01:29'
updated_date: '2026-11-14 20:37'
labels: []
dependencies:
  - TASK-104.02
references:
  - docs/build-charles.md
  - docs/task074-stage3.md
  - docs/task066-qualification.md
  - docs/task027-pressure-history-gap.md
  - docs/task104-stage3-verification.md
parent_task_id: TASK-104
type: task
ordinal: 103000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Build the implemented fresh-process feature and verify candidate assignment, restart initialization, warmup/collection/scoring, output isolation and normal/failure process lifecycle. Agree concrete scenarios and resource budgets only after implementation, and obtain explicit user approval before solver execution. Possible checks include sequential evaluations across a generation boundary, worker placement/restart overrides, failure/recovery and continuous-mode regression; these are topics for the proposal, not preauthorized runs.

Pressure-history modification and numerical correctness are explicitly deferred. No A/B/A score/field equality, fresh-launch equivalence or independence from uninitialized memory is required or established. Preserve existing restart clock semantics. All builds and tests, including CPU-only checks, use documented default_group/debug-gpu allocations and pinned environment.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 After implementation and before solver execution, a concrete proposal receives explicit user approval covering scenarios, inputs, evaluation/generation placement, warmup/collection, launches/steps, CPUs/RAM/GPUs, walltime, checks and stop/retry rules. No fixed scenario or run budget is authorized in advance.
- [x] #2 The verification build follows docs/build-charles.md in debug-gpu; source revision, commands/logs, executable identity and environment are retained. Compilation does not authorize solver execution.
- [x] #3 Approved evidence demonstrates a fresh process for each evaluation, correct assigned policy and effective worker restart, normal restart-initialized step/time, full per-evaluation warmup/collection, correct score/result identity and no second candidate in a process.
- [x] #4 Approved evidence demonstrates unique evaluation directories under the preserved outer layout, no output overwrite despite repeated steps, final output handling and successful exit before GPU-slot reuse or optimizer use of the result.
- [x] #5 Failure/recovery and continuous-mode coverage is documented using Stage 2 tests and any separately approved solver checks: no partial/failed scores, bounded shutdown/cleanup, retained failure evidence, no duplicate result on recovery, new identities for repeated evaluations and mode compatibility.
- [x] #6 All verification tests run on default_group/debug-gpu; retain job IDs, commands, resources, accounting and outputs. No unapproved extra scenario, automatic rerun or budget extension occurs; unexpected failures stop for review.
- [x] #7 Final evidence separates process isolation/lifecycle/scoring checks from numerical correctness. Pressure-history initialization/filter modifications remain explicitly deferred; no A/B/A numerical equality, reproducibility or uninitialized-memory-independence claim is made.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 The approved five-launch/41-step Task 97-like packet passes, compliant Task 104 build and Stage 2 evidence are retained, acceptance criteria are reviewed against that evidence, and the final report states the limited solver coverage and deferred numerical/pressure-history questions. This is sufficient for TASK-104.03 closure; no additional solver scenarios are required.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
User-approved minimal verification scope (supersedes the larger Stage 3 proposal in docs/task104-stage2.md):

1. Retain/review the Task 104 verification build evidence under docs/build-charles.md: source revision/diff, pinned TXE1 environment, commands/logs and executable hash. Use the Task 104 executable, not the historical Task 97 binary. A build alone does not establish solver verification.

2. Prepare Task 97-like Re550 level-0 inputs read-only from the original channel_sgs checkout: mesh/level0/restart.mles and runs/precursor_Re550_level0_dsm_actor_11bins_direct_width0p1_txe1_3m/{inputs/actor.json,inputs/mapping.json,inputs/reference.json,solver/final.05000000.sles}. Verify hashes and mesh/restart compatibility before execution; retain exact generated inputs. No production-file changes. Use fixed dt=0.000125, global_equal_bin, population=2, seed=17, sigma0=0.003, SYNC_INTERVAL 1, SLES output every step, COLLECTION_DIAGNOSTIC 2 and INSTANTANEOUS_DIAGNOSTIC 2.

3. Run sequentially on one worker/one GPU:
   A. Fresh-process campaign: two generations, four evaluations, initial warmup=2, ordinary warmup=1 (deliberately different), collection=5. Every evaluation must use initial warmup=2. Exactly four solver launches and 28 solver steps.
   B. Continuous-mode smoke test: one generation, two evaluations in one process; initial warmup=2, ordinary warmup=1, collection=5. Exactly one solver launch and 13 solver steps.
   Total ceiling: five solver launches and 41 solver steps; no overlap between campaigns.

4. Resource limits: one default_group/debug-gpu allocation, one node, four CPUs, 16 GiB RAM, one Volta GPU, ten minutes, no requeue. Fresh campaign command cap six minutes; continuous campaign cap two minutes; remaining two minutes reserved for preflight, checks and bounded cleanup. Startup timeout 90 seconds, evaluation timeout 120 seconds, normal shutdown timeout 30 seconds, all subordinate to campaign/allocation limits. No launch when remaining time cannot accommodate its bounds and cleanup. Use the documented pinned environment for every build/test; CPU-only preparer/checker validation also requires default_group/debug-gpu, not login-node execution, with its resource packet agreed before execution if not already covered.

5. Fresh-process checks: assignment/policy hash and generation/candidate/evaluation identities; effective configured restart; distinct solver launch per evaluation; registration at step 0/restart TIME; exactly two warmup steps excluded from scoring and five collection steps; correct result/scoring-window identity. Require unique evaluation directories, seven saved steps each, separate diagnostic files and no overwrite with repeated step numbers. Check receipt, completed final step/output, normal finalization and confirmed successful process exit before result admission or slot reuse. Verify the generation boundary, no duplicate results, no second candidate per process and no idle/stop extra launch. Adapt Task 97 independent SLES-based diagnostic checks to fresh evaluation directories/identities; compare scoring against each evaluation own fields, not across evaluations.

6. Continuous checks: one process handles both candidates, existing continuous clock/output semantics remain, and initial/ordinary warmup lengths are 2/1. No fresh-versus-continuous numerical equality comparison.

7. Retain job IDs/accounting/resources, commands, environment, input/executable hashes, manifests, process/descendant exit evidence, controller records, solver logs, SLES/CSV outputs and checker reports. Stop at the first unexpected failure, timeout, missing evidence or failed check; do not start continuous mode after fresh-mode failure. No automatic retry, extra scenario, fallback or budget extension. Cleanup remains bounded within the approved limits.

8. Closure scope: passing this packet, together with the retained compliant Task 104 build and Stage 2 development evidence, is sufficient to close TASK-104.03 after acceptance/evidence review. Worker-specific restart overrides, multiple workers, intentional failures, shutdown-timeout cleanup and recovery rely on retained Stage 2 tests; no additional real-solver coverage of those cases is required. Report these as host-tested rather than solver-qualified. Pressure-history modifications, numerical correctness/repeatability, A/B/A equality and independence from uninitialized memory remain explicitly deferred. This plan replaces the older 10-launch/330-step proposal and does not authorize it.

User-approved timing clarification: campaign deadlines supersede individual timeout maxima. Fresh campaign total360s = normal-completion deadline330s + cleanup reserve30s; continuous total120s = normal-completion deadline90s + cleanup reserve30s. At the normal deadline interrupt the owned campaign, fail the check and enter bounded cleanup; no retry/extension. Full individual timeout maxima need not fit simultaneously. Prepare a bounded launch script and validate fixture repair plus deadline behavior in one further default_group/debug-gpu CPU-only allocation (4 CPUs/16GiB/no GPU/10m/no requeue). Return for user review before any solver launch.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved scope revision: replace the proposed in-process flow reset with one fresh solver process per candidate. Startup cost is acceptable based on representative progress.log files (roughly one minute). Physical time and step follow existing restart initialization for every process; only evaluation identities and campaign work accounting increase across evaluations. Evaluation subdirectories are approved. Fail fast on solver failure, retain evidence, reject incomplete results, and use new identities/workspaces for repeated evaluations on recovery.

PRESSURE-HISTORY MODIFICATION IS EXPLICITLY DEFERRED. Preserve current initialization/filter numerical behaviour in this task. TASK-104.01 findings remain documented in docs/task104-stage1-reset-audit.md and docs/task027-pressure-history-gap.md; investigation and correction are separate future work. This is not approval of the existing numerics or evidence that the findings are harmless. Fresh processes remove previous-process carry-over but do not establish fully defined pressure history, numerical repeatability, or independence from uninitialized memory. Stage 1 Gate P is deferred out of scope; Gate C's in-process restore/monotonic-clock design is superseded by ordinary fresh-process restart semantics. Historical Stage 1 conclusions remain source-audit evidence, not the current implementation contract.

Normal evaluation completion must include result acknowledgement, completion of the solver step and normal finalization, then confirmed successful process exit before optimizer use of the result or GPU-slot reuse. Use a dedicated bounded shutdown timeout; timeout/nonzero exit fails the campaign and triggers bounded terminate/kill/reap cleanup, not a successful result or next launch.

Concrete solver verification scenarios and budgets will be proposed after implementation and require explicit approval. No solver execution is authorized by this scope revision. All development tests, including CPU-only tests, remain restricted to default_group/debug-gpu.

User confirmed active job uses a different executable and explicitly approved rebuilding/relinking CharLES. No solver execution approved.

Approved build-only step succeeded in job 6252037, default_group/debug-gpu, 4 CPUs/16 GiB/no GPU, elapsed 00:02:25, exit 0:0, peak step RSS 1934.39 MiB. Created ignored charles/Makefile.local selecting txe1. Configured JSON/native; clean-built channel_sgs_native and channel_sgs_adapter; ran solver vclean then default make with explicit worktree root/native paths. Evidence: build/task104-build-20261114-144745/ (build.sh, source revision/patch/status, environment, job details/accounting, full logs, archive/executable checksums, ldd, ELF/PTX inspection). Executable SHA256 8d857e48c7e913acd608b2761a6ba1eaea1cd67e5f87a6718d560c4b7f7d4e4a. No missing runtime libraries; CUDA units target sm_70. Compiler deprecation warnings present but build succeeded. No solver/test execution or numerical verification performed. Task remains In Progress pending separately approved verification scenarios.

User approved the proposed Task 97-like minimal verification scope and explicitly requested that passing it be sufficient for task closure. The plan now records the five-launch/41-step packet, checks, limits, retained Stage 2 coverage and closure boundary. No solver run, test, allocation or build was performed while recording this decision. Task remains In Progress; no verification criterion is marked complete by this scope approval.

User approved preparation/checker implementation and one CPU-only validation allocation: default_group/debug-gpu, one node, four CPUs, 16 GiB, no GPU, ten minutes, no requeue; stop on unexpected failure, no automatic retry. Explicit hold: return for user review after script validation and before launching any actual solver run.

Preparation implementation and CPU validation stopped for review, as required. Added scripts/prepare_task104_verification.py (real Task 97-like inputs, pinned Task 104 executable, exclusive packet directories, config/budget and hash receipts), src/channel_sgs/task104_verification.py (read-only fresh/continuous lifecycle, field/CSV and independent equal-bin fitness checks), synthetic tests and scripts/validate-task104-preparation.sh. Shared Task 97 checker accepts an explicit worker_id for evaluation subdirectories. Job6252240: default_group/debug-gpu, 4 CPUs/16GiB/no GPU, ten-minute cap/no requeue, FAILED1:0 after4:59. Expected absent-preparer red confirmed; validation41 passed/2 failed. Both unexpected failures are incomplete synthetic continuous SLES fixture records (new steps8-13 omit required RHO/RHOE); stopped without correction/rerun or extra allocation. Real-input preparation and fresh lifecycle regressions passed; standalone retained preflight packet command was not reached. Evidence artifacts/task104-preparation/6252240/ and slurm_logs/task104-preparation-6252240.{out,err}. docs/task104-stage3-verification.md records limitations and remaining launch-script/deadline review: 90/120/30s individual timeout maxima do not all fit the 120s continuous campaign cap, so effective deadline/launch admission must be settled without budget extension. No actual solver/MPI/GPU execution; explicit hold remains. Need user review before fixture repair/revalidation and before solver launch.

User approved correcting synthetic RHO/RHOE records, implementing the shared-deadline/30s-cleanup rule, preparing the verification launch packet and one further CPU validation under the same limits. Solver launch remains explicitly on hold.

Implemented the user-approved fixture/deadline fixes and prepared scripts/slurm-task104-verification.sh; solver submission remains on explicit review hold. Added RHO/RHOE to synthetic continuous SLES steps8-13, without solver/reader/tolerance changes. New standalone task104_deadline owner bounds the controller and descendants with 330s normal+30s cleanup (fresh) and90s normal+30s cleanup (continuous); expiry always fails even after child exit0, with bounded TERM/KILL/reap evidence. Prepared launch script retains pinned environment/hashes/resources, verifies allocation time remaining, runs the two campaigns sequentially, stops on failure and refuses invocation without explicit approval flag. CPU-only job6252381 COMPLETED0:0 in3:14 (default_group/debug-gpu,4CPUs/16GiB/noGPU,10m/no-requeue):51 tests passed in57.15s, including fixed fixtures and success/nonzero/expiry/escaped-child deadline tests; bash syntax and real-input preparation/hash verification passed. Expected missing-deadline-API red evidence retained. Artifacts: artifacts/task104-preparation/6252381/; retained nonlaunching preflight packet runs/t104-preflight-6252381. Final inspection found long native output paths: after the CPU job, shortened new campaign directory names to f/c and solver packet root to runs/<job-id>. Those final path-only changes were inspected but not rerun in a CPU allocation; tested source.sha256 and final review-source.sha256 distinguish snapshots. Historical CPU packet still uses long names and is evidence only, not runnable with final checker. docs/task104-stage3-verification.md records details/remaining review. No solver/MPI/GPU execution, no solver job submitted, no task closure or AC completion claimed.

User explicitly approved solver launch and task closure if the approved verification packet passes. Proceeding with the prepared five-launch/41-step script, one default_group/debug-gpu allocation (4 CPUs/16GiB/one Volta GPU/10m/no requeue), shared deadlines and stop-on-first-failure/no-retry rules. Review and retain accounting and lifecycle evidence before any closure.

Approved solver packet PASSED, job6252474: default_group/debug-gpu, d-7-1-2,4CPUs/16GiB/oneVolta,10m/no-requeue; COMPLETED0:0 in1:14, batch peakRSS1169.22MiB. Fresh:4 evaluations/2 generations,4 launches/28steps; continuous:2 evaluations/1 generation,1 launch/13steps. Both deadline owners completed normally with descendants_done and no expiry/forced cleanup. Final checker passed identity/restart/warmup/collection/output/exit and own-field fitness/CSV checks. Five solver logs each show one normal finalization, final steps7/7/7/7/13. No retry/extra scenario/extension. Evidence: runs/6252474/verification.json and retained campaigns/owner reports; artifacts/task104-verification/6252474/ contains source/environment/resources/accounting/log review; slurm_logs/task104-verification-6252474.{out,err}. Acceptance review and limited-coverage final report in docs/task104-stage3-verification.md. Compliant build job6252037 and Stage2 host-tested failure/recovery/override evidence retained. All seven AC and DoD reviewed against this approved closure boundary; no numerical correctness/repeatability, A/B/A equality or defined pressure-history/uninitialized-memory claim. Parent task not changed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed approved five-launch/41-step solver verification in job6252474 (COMPLETED0:0,1:14). Fresh-process lifecycle across two generations and continuous smoke passed, including own-field scoring, output isolation and successful process/descendant exit checks. Report: docs/task104-stage3-verification.md; raw evidence: runs/6252474/ and artifacts/task104-verification/6252474/. Retained compliant build and Stage2 host tests satisfy the agreed closure scope. Failure injection/recovery/worker overrides remain host-tested only; numerical correctness, pressure-history changes, repeatability and uninitialized-memory independence remain deferred.
<!-- SECTION:FINAL_SUMMARY:END -->
