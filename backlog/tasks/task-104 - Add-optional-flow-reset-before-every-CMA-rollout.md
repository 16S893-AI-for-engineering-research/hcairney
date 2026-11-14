---
id: TASK-104
title: Add optional fresh-process CMA candidate evaluations
status: In Progress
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
- [ ] #1 Fresh-process mode is opt-in; continuous mode remains the compatible default, and each candidate uses a new solver process loading the assigned policy and effective worker-specific configured restart.
- [ ] #2 Each evaluation preserves existing restart initialization of step/time, runs full initial_warmup_steps plus collection_steps, and retains consistent identities, scoring ranges and campaign work accounting without requiring solver clocks to increase across processes.
- [ ] #3 The campaign/segment/worker layout is preserved with unique evaluation subdirectories, configured diagnostic names and isolated outputs; metadata pins evaluation mode and rejects mode changes on resume.
- [ ] #4 Normal completion requires a validated acknowledged result and successful solver exit after ordinary finalization before optimizer use or slot reuse; bounded shutdown timeout and terminate/kill/reap cleanup fail fast, retain evidence and reject partial or failed evaluations.
- [ ] #5 Recovery follows trusted optimizer-state rules without double-counting results; repeated evaluations use new identities/workspaces. Pressure-history modifications are explicitly deferred and limitations documented without claims of numerical repeatability or uninitialized-memory independence.
- [ ] #6 Development tests and build/verification evidence use default_group/debug-gpu. Concrete solver verification is agreed after implementation and explicitly budget-approved before execution; process isolation, scoring, outputs and lifecycle are the scope, not pressure-history correction or A/B/A numerical equality.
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
<!-- SECTION:NOTES:END -->
