---
id: TASK-104
title: Add optional fresh-process CMA candidate evaluations
status: Done
assignee:
  - '@pi'
created_date: '2026-11-14 01:28'
updated_date: '2026-11-14 20:40'
labels: []
dependencies: []
references:
  - docs/task027-pressure-history-gap.md
  - docs/implement_cma_training.md
  - docs/cma-configuration.md
  - docs/build-charles.md
  - docs/task074-stage3.md
type: feature
ordinal: 100000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Add an opt-in mode that launches a fresh solver process for every CMA candidate, using each worker's effective configured flow restart. Keep the optimizer and GPU-slot organization persistent, continuous mode as the default, and the campaign/segment/worker outer layout. Add isolated evaluation subdirectories. Preserve existing restart initialization of solver step and physical time rather than offsetting clocks across candidates. Every evaluation receives full warmup and collection. Handle completion, shutdown, failures and recovery explicitly.

Pressure-history initialization/filter modifications are explicitly deferred to separate investigation and correction. Preserve existing numerical behaviour and document the known risks; numerical repeatability and pressure-history correctness are not acceptance requirements here. The completed Stage 1 audit is retained as historical evidence; its in-process reset proposal is superseded.

Deliver implementation/development tests followed by build and separately approved bounded solver verification. All tests, including CPU-only tests, must run in default_group/debug-gpu following project environment guidance. Agree the concrete verification plan after implementation; no solver run is currently authorized.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Fresh-process mode is opt-in; continuous mode remains the compatible default, and each candidate uses a new solver process loading the assigned policy and effective worker-specific configured restart.
- [x] #2 Each evaluation preserves existing restart initialization of step/time, runs full initial_warmup_steps plus collection_steps, and retains consistent identities, scoring ranges and campaign work accounting without requiring solver clocks to increase across processes.
- [x] #3 The campaign/segment/worker layout is preserved with unique evaluation subdirectories, configured diagnostic names and isolated outputs; metadata pins evaluation mode and rejects mode changes on resume.
- [x] #4 Normal completion requires a validated acknowledged result and successful solver exit after ordinary finalization before optimizer use or slot reuse; bounded shutdown timeout and terminate/kill/reap cleanup fail fast, retain evidence and reject partial or failed evaluations.
- [x] #5 Recovery follows trusted optimizer-state rules without double-counting results; repeated evaluations use new identities/workspaces. Pressure-history modifications are explicitly deferred and limitations documented without claims of numerical repeatability or uninitialized-memory independence.
- [x] #6 Development tests and build/verification evidence use default_group/debug-gpu. Concrete solver verification is agreed after implementation and explicitly budget-approved before execution; process isolation, scoring, outputs and lifecycle are the scope, not pressure-history correction or A/B/A numerical equality.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Retain completed Stage 1 audit and record the approved fresh-process scope and explicit numerical deferral.
2. Implement disposable single-evaluation solver processes under persistent controller/GPU slots, with isolated outputs, restart clocks, per-evaluation warmup, completion/shutdown, failure and recovery handling; retain development-test evidence.
3. After implementation, propose concrete build/solver verification and resource budgets for user approval, then perform only approved verification.

4. Parent closeout: review all six acceptance criteria against the completed Stage 1 audit, Stage 2 test/evidence report and approved Stage 3 build/solver verification; record coverage limits and close only if no in-scope work remains. Reuse retained objective evidence; no additional run or scope expansion.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved scope revision: replace the proposed in-process flow reset with one fresh solver process per candidate. Startup cost is acceptable based on representative progress.log files (roughly one minute). Physical time and step follow existing restart initialization for every process; only evaluation identities and campaign work accounting increase across evaluations. Evaluation subdirectories are approved. Fail fast on solver failure, retain evidence, reject incomplete results, and use new identities/workspaces for repeated evaluations on recovery.

PRESSURE-HISTORY MODIFICATION IS EXPLICITLY DEFERRED. Preserve current initialization/filter numerical behaviour in this task. TASK-104.01 findings remain documented in docs/task104-stage1-reset-audit.md and docs/task027-pressure-history-gap.md; investigation and correction are separate future work. This is not approval of the existing numerics or evidence that the findings are harmless. Fresh processes remove previous-process carry-over but do not establish fully defined pressure history, numerical repeatability, or independence from uninitialized memory. Stage 1 Gate P is deferred out of scope; Gate C's in-process restore/monotonic-clock design is superseded by ordinary fresh-process restart semantics. Historical Stage 1 conclusions remain source-audit evidence, not the current implementation contract.

Normal evaluation completion must include result acknowledgement, completion of the solver step and normal finalization, then confirmed successful process exit before optimizer use of the result or GPU-slot reuse. Use a dedicated bounded shutdown timeout; timeout/nonzero exit fails the campaign and triggers bounded terminate/kill/reap cleanup, not a successful result or next launch.

Concrete solver verification scenarios and budgets will be proposed after implementation and require explicit approval. No solver execution is authorized by this scope revision. All development tests, including CPU-only tests, remain restricted to default_group/debug-gpu.

Parent acceptance review completed at user request; TASK-104.01/.02/.03 are all Done. Reviewed artifacts/task104-stage2/verification.md, docs/task104-stage3-verification.md, configuration documentation and retained subtask evidence. No outstanding work within the revised fresh-process contract. Historical in-process/monotonic-clock proposals and older Stage 3 budgets are superseded, not open requirements.

AC1: Stage 2 opt-in/default compatibility, repeated-launch/native identity and worker restart-override tests passed; Stage 3 job6252474 confirmed four assigned fresh solver processes plus compatible one-process continuous execution. Worker-specific overrides remain host-tested, not solver-qualified.
AC2: Stage 2 restart-clock/warmup/budget/work tests and Stage 3 checker verify INIT step0/restart TIME, full initial warmup per fresh evaluation, five collected samples, unique identities and campaign accounting across two generations.
AC3: Stage 2 directory/manifest/diagnostic and metadata/resume-mode rejection tests passed; Stage 3 retained four isolated evaluation directories with seven saved steps each and separate diagnostics under the preserved layout.
AC4: Stage 2 gated-finalization, nonzero-after-result, shutdown-hang, descendant and substitute-Slurm tests verify pending-until-exit admission and bounded fail-fast cleanup. Stage 3 confirms final saved outputs, normal finalization and successful exit receipts/descendant completion. Intentional failure/timeout scenarios were host-tested only, as approved.
AC5: Stage 2 trusted recovery tests discard partial receipts, avoid duplicate committed results and use new identities/workspaces. docs/cma-configuration.md and Stage 1/2/3 reports explicitly defer pressure-history changes and make no repeatability or uninitialized-memory-independence claim.
AC6: Retained default_group/debug-gpu accounting: Stage 2 broad jobs6251471/6251472 (1120 passes,10 optional skips), final focused6251541 (75 passes,overlapping); compliant build6252037; CPU preparation6252381 (51 passes); separately approved solver6252474 (COMPLETED0:0,1:14,4CPUs/16GiB/oneVolta,5launches/41steps). Three unrelated baseline failures were reproduced on clean HEAD and explicitly excluded, not fixed or hidden; see artifacts/task104-stage2/verification.md. Unexpected earlier preparation failures stopped for review before an explicitly approved repair/revalidation. No extra solver scenario/retry/extension.

Evidence roots: artifacts/task104-stage1/, artifacts/task104-stage2/, build/task104-build-20261114-144745/, artifacts/task104-preparation/6252381/, artifacts/task104-verification/6252474/ and runs/6252474/verification.json. No additional tests/builds/solver allocations were needed or run for this parent review. No parent Definition of Done items are configured. Numerical correctness, pressure-history initialization/filter correction, A/B/A equality and uninitialized-memory independence remain explicitly outside this closure. No follow-up task created.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Delivered opt-in fresh-process CMA candidate evaluations while retaining continuous defaults, ordinary restart clocks, full per-evaluation warmup, isolated outputs, bounded clean-exit admission and trusted recovery. All three subtasks are Done and all six parent criteria reviewed against retained objective evidence: Stage 2 broad/focused host tests, compliant build6252037 and approved five-launch/41-step solver job6252474 (COMPLETED0:0). No in-scope blockers remain. Failure injection/recovery/worker overrides remain host-tested only; three unrelated baseline test failures and optional compiler skips are documented. Numerical correctness, pressure-history correction, repeatability and uninitialized-memory independence remain deferred. Final solver report: docs/task104-stage3-verification.md.
<!-- SECTION:FINAL_SUMMARY:END -->
