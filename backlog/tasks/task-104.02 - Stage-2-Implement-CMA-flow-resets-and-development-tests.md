---
id: TASK-104.02
title: 'Stage 2: Implement fresh-process CMA evaluations and development tests'
status: Done
assignee:
  - '@pi'
created_date: '2026-11-14 01:28'
updated_date: '2026-11-14 19:07'
labels: []
dependencies:
  - TASK-104.01
references:
  - src/channel_sgs/cma_controller.py
  - src/channel_sgs/cma_config.py
  - native/adapter/cma.cpp
  - native/include/channel_sgs/solver_cma.inc
  - docs/cma-configuration.md
  - docs/build-charles.md
  - docs/task074-stage3.md
parent_task_id: TASK-104
type: feature
ordinal: 102000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Implement optional fresh-process candidate evaluation instead of in-process flow reset. Retain the optimizer and worker GPU slots, but launch one solver process per assigned candidate from that worker's effective configured restart. Preserve normal restart step/time initialization. Use evaluation subdirectories under existing worker directories, full warmup per evaluation, and explicit result acknowledgement and clean-exit handling. Continuous mode remains unchanged.

Pressure-history modifications are explicitly deferred: do not reorder initialization, widen filtering, or change shared startup numerics in this task. Document known initialization/coverage risks and do not promise numerical repeatability. No in-process state-restoration machinery or fixed A/B/A numerical-equality driver is required.

Development tests, including CPU-only tests, run only in documented default_group/debug-gpu allocations. Follow project guidance for development compilation. Real solver execution and full verification belong to Stage 3 after a concrete plan and budget are approved.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 An opt-in fresh-process evaluation mode is supported; continuous mode remains the default and existing configurations remain compatible.
- [x] #2 Each real assignment launches exactly one solver process with the assigned policy and effective worker restart; no process takes a second candidate and no process launches for idle/stop conditions. Worker-specific restart overrides remain supported.
- [x] #3 Solver step/time follow existing restart initialization for every process; per-instance registration/result validation supports repeated clock ranges while evaluation identities and campaign work accounting remain unambiguous.
- [x] #4 Every fresh-process evaluation receives initial_warmup_steps then collection_steps, with correct scoring exclusion of warmup, per-process NSTEPS budgets, result validation and total-work accounting. Continuous-mode warmup/budget behaviour is unchanged.
- [x] #5 Unique evaluation directories beneath campaign/segment/worker preserve configured diagnostic names and isolate outputs with repeated step numbers; manifests map evaluations to assignment, policy, worker and restart identities.
- [x] #6 Acknowledged result delivery leads through the completed solver-step tail and normal finalization to confirmed successful process/job-step exit before optimizer use or slot reuse. A dedicated bounded shutdown timeout escalates through terminate/kill/reap and is treated as failure.
- [x] #7 Crashes, missing/incomplete results, nonzero exits and shutdown timeouts fail fast with retained evidence and no accepted failed score. Recovery uses existing trusted optimizer-state rules, avoids duplicate results and gives repeated evaluations new identities/workspaces.
- [x] #8 Evaluation mode is pinned in scientific metadata and mode changes on resume are rejected. Existing continuous-mode launch/lifecycle behaviour is preserved.
- [x] #9 Development tests cover repeated launches, assignment/policy identity, restart clocks/overrides, per-evaluation warmup/scoring/budgets, generation boundaries, directory isolation, completion/exit ordering, timeouts/cleanup, recovery and continuous-mode compatibility; commands and allocation evidence are retained from debug-gpu.
- [x] #10 Configuration/design documentation describes fresh-process semantics, output layout, failures/recovery, shutdown and deferred pressure-history risks. No pressure-history numerical changes or numerical A/B/A equality requirement is introduced; concrete solver verification is returned for review after implementation.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add evaluation.mode=continuous|fresh_process (continuous default), dedicated communication.shutdown_timeout, per-process budgets and scientific mode pinning with legacy continuous compatibility. Keep INIT step 0/restart TIME.
2. Add a fresh-process coordinator alongside the unchanged continuous owner: reserve assignments before launch, validate instance-bound registration/activation/result, acknowledge validated but pending results, and admit to controller/storage only after launcher confirms clean exit.
3. Materialize exclusive evaluation subdirectories and identity/restart/policy manifests on existing slots. Reuse existing local and Slurm ownership/cleanup components per instance; no launch for idle/stop. Bound startup and post-ack shutdown separately.
4. Extend native configuration/session/evaluation to bind a process to exactly one assignment and stop locally after result acknowledgement, allowing the completed step tail and normal finalization without requesting another candidate. No numerical startup/filter changes.
5. Develop tests first in default_group/debug-gpu CPU-only allocations; cover config/budgets/metadata, native session, local and substitute-Slurm campaigns, failures, timeout, isolation, recovery, and continuous regressions. Retain allocation/command evidence.
6. Document behavior and deferred pressure-history risks; return a concrete Stage 3 solver verification proposal for review without running it.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved scope revision: replace the proposed in-process flow reset with one fresh solver process per candidate. Startup cost is acceptable based on representative progress.log files (roughly one minute). Physical time and step follow existing restart initialization for every process; only evaluation identities and campaign work accounting increase across evaluations. Evaluation subdirectories are approved. Fail fast on solver failure, retain evidence, reject incomplete results, and use new identities/workspaces for repeated evaluations on recovery.

PRESSURE-HISTORY MODIFICATION IS EXPLICITLY DEFERRED. Preserve current initialization/filter numerical behaviour in this task. TASK-104.01 findings remain documented in docs/task104-stage1-reset-audit.md and docs/task027-pressure-history-gap.md; investigation and correction are separate future work. This is not approval of the existing numerics or evidence that the findings are harmless. Fresh processes remove previous-process carry-over but do not establish fully defined pressure history, numerical repeatability, or independence from uninitialized memory. Stage 1 Gate P is deferred out of scope; Gate C's in-process restore/monotonic-clock design is superseded by ordinary fresh-process restart semantics. Historical Stage 1 conclusions remain source-audit evidence, not the current implementation contract.

Normal evaluation completion must include result acknowledgement, completion of the solver step and normal finalization, then confirmed successful process exit before optimizer use of the result or GPU-slot reuse. Use a dedicated bounded shutdown timeout; timeout/nonzero exit fails the campaign and triggers bounded terminate/kill/reap cleanup, not a successful result or next launch.

Concrete solver verification scenarios and budgets will be proposed after implementation and require explicit approval. No solver execution is authorized by this scope revision. All development tests, including CPU-only tests, remain restricted to default_group/debug-gpu.

Initial inspection found a clock-semantics ambiguity requiring user clarification before implementation: existing CMA preparation deliberately emits INIT step 0 and expects step=0 with restart TIME preserved (cma_solver_input.effective_solver_input; cma_config.prepare_cma_config). Stage 2 asks for ordinary restart step/time initialization, which could instead mean retaining restart STEP. Continuous mode must remain unchanged. Asked which fresh-process behavior is intended. No source changes, tests, builds, or solver execution performed.

User clarified startup clocks: every fresh-process evaluation retains existing CMA startup behavior, INIT step 0 and restart TIME. Preserve both the generated directive and independently expected registration clocks.

Implemented optional fresh_process mode with INIT step 0/restart TIME, per-process budgets, isolated evaluation manifests/policy files, instance-bound native registration and one-assignment stop-after-receipt behavior. Separate fresh-process owner keeps validated results pending until normal process/descendant/Slurm-step exit; local wrapper reuses child subreaping and Slurm reuses authenticated ownership/cleanup. Added CPU lifecycle/native/Slurm/recovery tests and configuration/design documentation. Debug-gpu jobs 6251292: 126 passed; 6251305: 58 passed. Broader regression is in progress; no real solver build/run or numerical pressure-history changes.

Final evidence: debug-gpu 6251471 passed 525 tests; 6251472 passed 595 with 10 optional nvcc compiler checks skipped. Three unrelated failures explicitly deselected after clean-HEAD archive 6251464 reproduced all three unchanged (analysis --ylim expectation; retained collection 250000 vs expected 400000; inherited 4 vs expected 20 CPUs). Broad 6251354 also found a fresh Slurm cleanup command-budget leak; fixed by restoring the separate cleanup timeout and retested. A final missing-local-descendant-proof test failed as intended in 6251520; fixed to retain scratch and report unresolved cleanup, then 6251541 passed all 75 fresh/local/Slurm/startup/recovery tests. Retired snapshots/owners/peers are released rather than retained across the campaign. All development jobs terminal; no test allocation remains active. Commands, source hashes, accounting and per-criterion review retained in artifacts/task104-stage2/. git diff whitespace checks passed. No real solver build/run, GPU execution, or pressure-history numerical change. docs/task104-stage2.md returns a concrete Stage 3 proposal (10 solver launches / 330 steps plus separate build budget) for explicit review; TASK-104.03 not started.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented optional evaluation.mode=fresh_process with step 0/restart TIME on every process, full initial warmup, per-process NSTEPS and isolated assignment/policy/restart manifests. Scores stay pending through acknowledgement, normal process/descendant/job-step exit, then enter the optimizer; failures/timeouts reject scores and retain cleanup evidence. Continuous defaults and legacy metadata compatibility preserved; trusted recovery uses new segment identities/workspaces. Verified by 1120 passing broad tests (10 optional compiler skips, 3 clean-HEAD-reproduced unrelated failures deselected) plus 75 passing final cleanup/lifecycle regressions, all default_group/debug-gpu CPU-only. Pressure-history numerics untouched; no real solver execution. Documentation and proposed Stage 3 build/run budget returned for review in docs/task104-stage2.md.
<!-- SECTION:FINAL_SUMMARY:END -->
