---
id: TASK-027
title: Implement restart validation and interrupted-episode recovery
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-24 22:16'
updated_date: '2026-10-31 21:26'
labels:
  - stage-6
milestone: m-5
dependencies:
  - TASK-026
references:
  - implementation_plan.md
  - docs/checkpoints.md
  - docs/checkpoint-solver-audit.md
type: task
ordinal: 27000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M6.2. Source: implementation_plan.md §8 Stage 6.

Purpose and scope
Implement actual restore/resume of TASK-026 completed-boundary checkpoints, preserving the association between continuing flow and learning state. Resume only from the committed LATEST checkpoint. Discard all incomplete episode work after that checkpoint; mid-episode flow/accumulator restoration is out of scope. Preserve the original run endpoint; completed-run extension is unsupported.

Restore contract
Review TASK-026 handoff, docs/checkpoints.md, docs/checkpoint-solver-audit.md and current code before planning. Validate complete checkpoint integrity, configuration/artifact/build/environment identities and matching solver restart before launch. Restore networks, both optimizers, retained replay arrays/metadata/insertion order, RNG state, counters, current/pending policies, admission and completed-transaction history. Use a fresh sibling execution segment without modifying previous outputs; preserve persistent run identity and checkpoint lineage. Create fresh connections and finite deadlines.

The saved solver position is post-collection-pre-pressure-filter-tail-v1, not an ordinary next-step startup. Allocate first, then restore matching wall/PI histories and companion prepared arrays after temporary initialization; retain the already-prepared old-policy first RHS, reconstruct PI effective force without another controller update, execute the pending captured-step tail exactly once, then activate the saved pending policy at the original next tracking index. No extra old-policy flow step, repeated collection/update or repeated filter tail is permitted.

Pinned settings and allowed operational changes
All run-affecting settings remain pinned, including numerical settings, seeds, hardware/software environment, thread counts, inputs, checkpoint policy and diagnostic modes. Allow only fresh socket addresses/ports, automatically assigned new segment paths, console verbosity that enables no additional numerical work, scheduler/job metadata, and fresh finite process-supervision timeouts within approved resource limits. Record permitted changes in segment lineage. Input relocation is unsupported initially.

Failure policy
Fail clearly without silent checkpoint fallback or configuration substitution. Reject corrupt/missing LATEST or components, mismatched identities and completed-run checkpoints before process launch. Report failing components and expected/actual identities. Reject occupied ports without killing unrelated processes. Enforce exclusive execution per persistent run; do not automatically steal uncertain locks. Preserve failed segment directories and logs; a retry creates another fresh segment from the latest committed checkpoint, never partial newer work. On post-launch failure, stop both managed processes, record failure and preserve the valid checkpoint. No automatic retry loop.

Numerical acceptance
Require exact restored values/bytes for directly loaded arrays and state (without numerical conversion), including weights, optimizer state, replay, RNG, counters, policy bytes and saved solver/controller arrays. Require identical next CPU random draws, replay samples, updates and policy snapshots in the pinned deterministic environment. Exact solver numerical agreement is the initial continuation target. Compare numerical contents, not whole files whose execution metadata legitimately differs. Report first divergence and maximum absolute/relative field differences, covering conservative/prepared fields, wall/PI histories and pressure-filter history. Never choose a tolerance after seeing differences and declare the same comparison passed. Any failed comparison must be reported to the user and requires user review before proceeding; investigate or propose field-specific tolerances only after that review, and obtain agreement before a new acceptance comparison. Short-run agreement is not long-run or physical validation.

Agreed actual-solver test: mid-episode interruption only
Use the existing four-episode, four-steps-per-episode validation shape with fixed matching seeds/settings and checkpoint interval 2. Run a 16-step uninterrupted baseline. In a second persistent run, commit the checkpoint after episode 2 at step 8, then interrupt episode 3 after confirmed collection of at least one tracked row but before episode completion. Use an event-driven test hook rather than a timed sleep; do not change numerical calculations or create a newer checkpoint on interruption. Resume LATEST into a fresh segment for the remaining 8 steps, finishing at the original four-episode endpoint. Prove unfinished rows were not admitted, no update was duplicated, and continuation/final checkpoint agree with the reference. No separate clean-boundary interruption scenario or stop-after-checkpoint feature is required.

Resource and review boundaries
Total CFD work across ALL solver executions for this task, including failed attempts and discarded work, must stay strictly below 40 steps (at most 39). Conservatively count an interrupted started step as one. Intended work is baseline16 + interrupted8 plus partial episode3 + restored8. No exact sub-allocation is required. Track aggregate usage and do not start work that could breach the cap. Failed comparisons require user review before proceeding even if budget remains. Retain the documented non-step smoke limits: compatible idle GPU checks, at least 8 GiB GPU available, 8 GiB host allocation, 10 GiB disk reservation, at most 300 s per invocation/900 s aggregate solver execution, and 1 GiB new diagnostic/log output beyond checkpoint reservations; confirm suitability before execution. Build limits: at most 2 jobs, 1800 s each, 5 GiB new files; bounded CPU checks: 300 s each, 2 GiB target RSS. Long runs, expanded resources or work beyond the agreed scope require explicit approval.

CPU tests must cover deterministic state continuation, partial reception, admission/learning/publication rollback and duplicate prevention, interrupted checkpoint publication, restore-startup failures, corrupt/incompatible/completed checkpoints, exclusive execution and preservation of previous outputs. CPU substitutes do not establish solver integration.

This task update records agreed requirements only; it does not start implementation or launch tests. Keep project-specific changes local under channel_sgs except for the user-authorized update of the original pinned solver source used for actual training. TASK-027 must integrate TASK-027.01 timing changes and the remaining required checkpoint/restart changes into that original solver source, not leave them only in a temporary mirror or patch file. Identify and record the exact target path/revision, preserve unrelated changes, retain reproducible patches and before/after identities, rebuild the matching adapter and solver, and pin the resulting sources/builds for qualification and training handoff. Other reference projects and legacy smarties remain unchanged. This supersedes the earlier inspection-only restriction solely for the designated original training solver source.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Latest-only resume validates complete configuration/artifact/build/environment identities and matching solver restart, rejects unsupported/completed checkpoints, and preserves the original endpoint and pinned run-affecting settings; only the documented operational allowlist may change.
- [ ] #2 Restore reconstructs learner/optimizer/replay/RNG/counters/policies and completed-transaction history in a fresh sibling segment with stable persistent identity, fresh connections/deadlines and preserved previous outputs; solver allocation/history/companion restore executes the saved pending tail exactly once before next-policy activation.
- [ ] #3 All incomplete work after the committed checkpoint is discarded: no partial episode admission, stale post-checkpoint history reuse or duplicate learning update occurs. Deterministic CPU tests cover interrupted reception/admission/learning/publication, checkpoint publication and restore-startup failures.
- [ ] #4 Exact restored-state and deterministic CPU continuation checks pass. Actual solver comparison targets exact numerical agreement and reports relevant field differences; every failed comparison is reported and blocks further work pending user review, with any proposed tolerance agreed before a new acceptance comparison.
- [ ] #5 A bounded actual-solver test compares the 16-step/four-episode baseline against interruption during episode 3 after a committed step-8 checkpoint and confirmed partial tracked-row collection, followed by latest-only restore for the remaining 8 steps. Event-driven interruption, discarded work, original endpoint, final checkpoint and aggregate CFD usage strictly below 40 steps are verified; no separate clean-boundary scenario is required.
- [ ] #6 Failure handling rejects corrupt/missing/mismatched state, occupied ports and concurrent execution without silent fallback, unrelated process termination or automatic retries; failed segments/logs and the last committed checkpoint are preserved and retries use fresh segments within remaining approved limits.
- [ ] #7 Supported restart guarantees, exclusions, numerical comparison rules, allowed operational changes, failure messages, resource accounting, exact launch/resume/analysis commands and extended recovery handoff are documented; implemented, CPU-verified, actual-solver-verified and blocked checks remain explicitly distinguished.
- [ ] #8 Both new solver test runs derive from the validated TASK-023/TASK-025 configuration and retained inputs, with required checkpoint/restart changes documented. Fresh directories/identities preserve historical evidence. A newly generated uninterrupted baseline, interrupted execution and resumed continuation use the same recorded and verified code/build versions, software environment and numerical settings; historical baseline results are not a substitute.
- [ ] #9 The original pinned solver source intended for actual training includes TASK-027.01 and all required TASK-027 solver changes, with its exact path/revision, preserved unrelated edits, reproducible changes and source/build identities recorded. The matching adapter and solver are rebuilt, and the qualified implementation is the one supplied for training, not only a patched temporary mirror.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review TASK-026 capture/audit and TASK-023/025 retained settings; preserve the approved exact-tail and resource contracts.
2. Test-first implement validated latest-only learner/replay/RNG/history restoration and exclusive fresh-segment startup, with pinned identities and an operational allowlist.
3. Implement project-local solver allocation/history/companion restoration and captured-tail re-entry, plus event-driven mid-episode interruption and exact field comparison/accounting.
4. Run bounded CPU checks (one numerical thread, CUDA hidden, <=300s/command, <=2GiB target RSS); builds <=2 jobs/1800s/5GiB.
5. Confirm idle compatible GPU >=8GiB free, host8GiB/disk10GiB suitability; pin updated sources/build/settings and generate fresh matching baseline/interruption runs. Maintain persistent aggregate solver ledger: <=39 started steps, <=300s/invocation and <=900s aggregate; diagnostics <=1GiB beyond checkpoint reservations, no automatic retries.
6. Compare exact continuation/final states; any failed numerical comparison stops work for user review. Document commands, results, limits and unverified gates before finalization.

7. Integrate required timing/capture/restore changes into the designated original training solver source, preserving unrelated edits; rebuild adapter and solver and use matching recorded source/build identities for qualification and training handoff. Resolve the target path/revision before modifying it; do not defer this integration until after qualifying a different implementation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved scope clarification: latest-only resume; pin all run-affecting settings with the documented operational allowlist; discard unfinished episodes; exact continuation as initial target; use only the event-triggered mid-episode interruption scenario against the existing 16-step baseline. Aggregate CFD steps must be strictly less than 40, including failed/discarded work. Failed comparisons must be reported and require user review before proceeding. This supersedes the earlier separate clean-boundary comparison proposal. Requirements update only: status remains To Do, no implementation, tests or acceptance checks performed.

Validation setup clarification (user approved): Base both the new uninterrupted baseline and the interrupted/restarted test on the validated TASK-023/TASK-025 live-run configuration and retained inputs. Preserve the mesh, initial flow state, actor, reference data, numerical settings, seeds and smoke-test learner settings. Document any changes required for checkpoint/restart testing. Review the actual TASK-023/TASK-025 handoffs and configurations to identify the validated setup rather than assuming that matching episode/step counts is sufficient. Use fresh run directories and identities; do not reuse or modify historical run outputs. Generate a NEW uninterrupted baseline using the same updated implementation as the interrupted run and resumed continuation; historical baseline results do not replace this comparison. Record and verify the exact code/build versions: source revision plus any uncommitted changes, solver executable and relevant learner-code hashes, software environment and numerical settings. Require those versions/settings to match across the new baseline, interrupted execution and resume, and reject resume if they have changed. This means using the updated implementation with TASK-027 restore support, not reverting to the old TASK-023/TASK-025 implementation.

Implementation started; paused for clarification before native solver/format changes. Implemented validated lower-level CPU restore (networks/both optimizers/replay direct arrays+order/RNG/counters/current+pending bytes/admission+completed transaction/released history/fresh deadlines), latest-only/closed operational allowlist/occupied-port/kernel-lock primitives (NOT wired into launch), and capture publication retry naming that preserves abandoned evidence. Changed src/channel_sgs/checkpoints.py; added src/channel_sgs/{checkpoint_restore,resume}.py; tests/test_{checkpoint_restore,checkpoint_rollback,resume_startup}.py; docs/task027-progress.md. Exact CPU restored-state/next-draw/sample/update/publication checks pass. Partial reception/admission/learning/publication rollback and duplicate prevention pass. Focused38 passed21.39s; full1443 passed182 optional skips196.50s peak392292KiB under one-thread/CUDA-hidden/300s/2GiB limits; exact commands/logs and remaining work in docs/task027-progress.md and evidence/task027. Expected missing-API/publication-collision red checks retained. No failed numerical acceptance comparison. No GPU query/build/solver/CFD; aggregate task solver usage0 steps/0s, budget unconsumed. No criteria checked.
Clarification requested: runIgGpu has uncaptured local time_prev, used by pending tail processStep(time-time_prev) for statistics, and updated only after that call. Startup sets it to TIME and uses processStep(0,true), not the saved pending tail. RK updates TIME via multiple additions, so subtracting DT is not a general exact reconstruction. Existing prepared schema1 lacks this continuation input. Recommended extend/version capture metadata to save the exact loop value, reject old checkpoints lacking it for production resume rather than infer. This changes supported TASK026-format restore compatibility; asking user before proceeding. Selected smoke has SYNC_INTERVAL1/no explicit stats, and this is source-level missing bookkeeping, NOT a measured solver divergence. Details/source lines in docs/task027-progress.md. Remaining: native allocation/history/companion/tail restore; full exclusive fresh-segment startup/CLI; event-driven partial-row interruption; field comparator/resource ledger; bounded matching new baseline/interruption/resume evidence. Task remains In Progress.

User requested tracking the missing solver-tail timing fix as a separate subtask rather than continuing implementation now. Created TASK-027.01 (To Do, unassigned): Preserve exact solver tail timing in versioned checkpoints. It covers exact time_prev capture/restore interface, explicit format versioning, clear rejection of older checkpoints missing required timing while retaining integrity inspection, bounded tests and documentation. TASK-027 remains In Progress; native restore/actual-solver continuation awaits this subtask. No source changes or tests/runs performed in this task-management follow-up; existing solver budget remains unconsumed.

TASK-027.01 completed: new capture uses prepared schema2 saving exact pre-tail loop time_prev; schema1 is integrity-inspectable only and both latest_checkpoint/restore_service reject it for continuation. Capture ABI now forwards time_prev; project-local mirror patched and patch+before/after hashes retained under scripts/solver_patches/task-027.01*. C++11 PendingTailTiming plus native read_tail_time_prev provide validated one-shot normal processStep(saved_TIME-saved_time_prev), not initial processStep(0,true); full solver startup/re-entry remains UNWIRED parent work. Updated docs/task027-progress.md contains integration sequence, nearby loop input/diagnostic limits, changed paths, exact commands and results. Final1474 CPU passed/182 optional skips219.18s peak392184KiB; adapter10.26s and local solver18.04s compile/link only; binary57829975bb7281fb892166686aafb32a94fc20e9768ff841e28f6d66f3d045df. Historical preparation/build pins stale; prepare matching fresh runs only after parent implementation. No solver invocation/GPU/CFD; aggregate0 steps/0s, no separate scenario/budget. Parent criteria remain unchecked; actual solver qualification explicitly pending.

User explicitly clarified that actual training will use the original solver source and requires updating it within TASK-027. This authorizes the narrow exception to the prior reference-source inspection-only restriction for that designated source. TASK-027.01 remains complete; parent TASK-027 now owns integration of its patch plus remaining restart changes into the original training source. This update records requirements only: no solver source modified, no build/test/solver run launched, no acceptance criterion checked; existing resource/review limits remain unchanged.

Resolved original training solver target: /mnt/cissnei_data1/hcairney/PyCharLES_SGS_HC_MOD/charles_sources/CharLES_Save_newNudging_BL_TensorSGS/src/BFM_RL_HC_TEST/ (solver root is two levels above). Read-only comparison in this conversation confirmed the original source includes recorded TASK-006.01/010/011/012 changes; original cti_solver_ig_gpu.cu SHA256 is 264ec7d5e9325384eae38a42fe5cb6aa0a74c0a0a3e13d7b3435d748a8e19da9, exactly the TASK-027.01 before identity. Compared original BFM_RL_HC_TEST directory with build/task026-solver/src/BFM_RL_HC_TEST excluding compiled objects/libraries/executables: only cti_solver_ig_gpu.cu differs, consistent with the timing patch. Reverify current files and unrelated edits before integration; do not blindly replay older patches. The 27.1 expected after hash is 26901b6a201510745e1649dacd49526557b9bd4076c10ecbd2344b816b5c4969 before further parent changes. Original-source integration must precede solver qualification: new baseline/interrupted/resumed runs must use the rebuilt original training implementation with matching recorded versions. Documentation and patch identity prose saying never modify reference sources is historical and superseded for this designated source only; reconcile it during implementation. No solver sources modified or builds/tests/solver runs launched in this scope-clarification conversation; recorded aggregate CFD usage remains 0 steps/0 seconds. Start a new session by reading this task, completed TASK-027.01, docs/task027-progress.md, docs/checkpoints.md, docs/checkpoint-solver-audit.md, and TASK-023/025 validation handoffs; inspect the current working tree before implementing.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @openai
created: 2026-10-31 18:53
---
TASK-026 handoff: capture implemented/CPU verified; see docs/checkpoint-solver-audit.md and docs/checkpoints.md. Saved position is post-collection-pre-pressure-filter-tail-v1: old-policy first RHS is already prepared; volume pressure average is companion-only; wall histories are in flow.sles but startup RHS rebuild updates them again. Restore must allocate then reload matching histories/prepared arrays, restore PI effective force without a new update, execute the pending captured-step tail once, then activate the saved pending policy at next_tracking_index. Use a fresh sibling execution segment and fresh sockets/deadlines; preserve run identity, replay order/RNG, optimizers, completed transaction history and original endpoint; completed-run extension unsupported. No production resume CLI or solver equivalence is implemented. Final CPU1433 pass/182 optional skips, local binary compiles; GPU/CFD was NOT executed. Proposed separately approved baseline16 + interrupted8 + restored8-step comparison, prerequisites/budgets/commands are documented. This comment does not start TASK-027 or authorize solver runs.
---
<!-- COMMENTS:END -->
