---
id: TASK-104.03
title: 'Stage 3: Build and verify fresh-process CMA lifecycle on debug-gpu'
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-14 01:29'
updated_date: '2026-11-14 19:52'
labels: []
dependencies:
  - TASK-104.02
references:
  - docs/build-charles.md
  - docs/task074-stage3.md
  - docs/task066-qualification.md
  - docs/task027-pressure-history-gap.md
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
- [ ] #1 After implementation and before solver execution, a concrete proposal receives explicit user approval covering scenarios, inputs, evaluation/generation placement, warmup/collection, launches/steps, CPUs/RAM/GPUs, walltime, checks and stop/retry rules. No fixed scenario or run budget is authorized in advance.
- [ ] #2 The verification build follows docs/build-charles.md in debug-gpu; source revision, commands/logs, executable identity and environment are retained. Compilation does not authorize solver execution.
- [ ] #3 Approved evidence demonstrates a fresh process for each evaluation, correct assigned policy and effective worker restart, normal restart-initialized step/time, full per-evaluation warmup/collection, correct score/result identity and no second candidate in a process.
- [ ] #4 Approved evidence demonstrates unique evaluation directories under the preserved outer layout, no output overwrite despite repeated steps, final output handling and successful exit before GPU-slot reuse or optimizer use of the result.
- [ ] #5 Failure/recovery and continuous-mode coverage is documented using Stage 2 tests and any separately approved solver checks: no partial/failed scores, bounded shutdown/cleanup, retained failure evidence, no duplicate result on recovery, new identities for repeated evaluations and mode compatibility.
- [ ] #6 All verification tests run on default_group/debug-gpu; retain job IDs, commands, resources, accounting and outputs. No unapproved extra scenario, automatic rerun or budget extension occurs; unexpected failures stop for review.
- [ ] #7 Final evidence separates process isolation/lifecycle/scoring checks from numerical correctness. Pressure-history initialization/filter modifications remain explicitly deferred; no A/B/A numerical equality, reproducibility or uninitialized-memory-independence claim is made.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review completed implementation and development evidence.
2. Propose a concrete bounded verification plan and resources; wait for explicit user approval before solver execution.
3. Build under project guidance and execute only the approved checks, retaining lifecycle, clock, scoring, output and failure evidence as applicable.
4. Report findings and limitations, explicitly retaining the pressure-history deferral and avoiding numerical-independence claims.

Build-only step approved by user: inspect worktree paths, configure TXE1 locally, clean-build native libraries and CharLES in a default_group/debug-gpu allocation (4 CPUs, 16 GiB, 30 minutes, no GPU), and retain source/environment/build/inspection evidence. Stop on unexpected failure; no solver or test execution.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved scope revision: replace the proposed in-process flow reset with one fresh solver process per candidate. Startup cost is acceptable based on representative progress.log files (roughly one minute). Physical time and step follow existing restart initialization for every process; only evaluation identities and campaign work accounting increase across evaluations. Evaluation subdirectories are approved. Fail fast on solver failure, retain evidence, reject incomplete results, and use new identities/workspaces for repeated evaluations on recovery.

PRESSURE-HISTORY MODIFICATION IS EXPLICITLY DEFERRED. Preserve current initialization/filter numerical behaviour in this task. TASK-104.01 findings remain documented in docs/task104-stage1-reset-audit.md and docs/task027-pressure-history-gap.md; investigation and correction are separate future work. This is not approval of the existing numerics or evidence that the findings are harmless. Fresh processes remove previous-process carry-over but do not establish fully defined pressure history, numerical repeatability, or independence from uninitialized memory. Stage 1 Gate P is deferred out of scope; Gate C's in-process restore/monotonic-clock design is superseded by ordinary fresh-process restart semantics. Historical Stage 1 conclusions remain source-audit evidence, not the current implementation contract.

Normal evaluation completion must include result acknowledgement, completion of the solver step and normal finalization, then confirmed successful process exit before optimizer use of the result or GPU-slot reuse. Use a dedicated bounded shutdown timeout; timeout/nonzero exit fails the campaign and triggers bounded terminate/kill/reap cleanup, not a successful result or next launch.

Concrete solver verification scenarios and budgets will be proposed after implementation and require explicit approval. No solver execution is authorized by this scope revision. All development tests, including CPU-only tests, remain restricted to default_group/debug-gpu.

User confirmed active job uses a different executable and explicitly approved rebuilding/relinking CharLES. No solver execution approved.

Approved build-only step succeeded in job 6252037, default_group/debug-gpu, 4 CPUs/16 GiB/no GPU, elapsed 00:02:25, exit 0:0, peak step RSS 1934.39 MiB. Created ignored charles/Makefile.local selecting txe1. Configured JSON/native; clean-built channel_sgs_native and channel_sgs_adapter; ran solver vclean then default make with explicit worktree root/native paths. Evidence: build/task104-build-20261114-144745/ (build.sh, source revision/patch/status, environment, job details/accounting, full logs, archive/executable checksums, ldd, ELF/PTX inspection). Executable SHA256 8d857e48c7e913acd608b2761a6ba1eaea1cd67e5f87a6718d560c4b7f7d4e4a. No missing runtime libraries; CUDA units target sm_70. Compiler deprecation warnings present but build succeeded. No solver/test execution or numerical verification performed. Task remains In Progress pending separately approved verification scenarios.
<!-- SECTION:NOTES:END -->
