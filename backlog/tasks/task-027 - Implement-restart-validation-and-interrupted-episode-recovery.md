---
id: TASK-027
title: Implement restart validation and interrupted-episode recovery
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-24 22:16'
updated_date: '2026-11-01 06:14'
labels:
  - stage-6
milestone: m-5
dependencies:
  - TASK-026
references:
  - implementation_plan.md
  - docs/checkpoints.md
  - docs/checkpoint-solver-audit.md
  - docs/task027-startup-progress.md
  - docs/task027-history.md
  - docs/task027-pressure-history-gap.md
type: task
ordinal: 27000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Start here

Implement and qualify restore from TASK-026 completed-boundary checkpoints. The recovery path is largely written and CPU-tested; original-solver hooks compile, but actual solver recovery has NEVER been run. Do not restart implementation from scratch or treat compilation as solver evidence.

Read this task first, then docs/task027-startup-progress.md for implementation details/commands. docs/task027-history.md indexes the preserved chronology; older progress notes are historical where they conflict with this task. Review docs/checkpoints.md, docs/checkpoint-solver-audit.md and TASK-023/025 retained validation handoffs before changing or preparing solver work. TASK-027.01 and TASK-027.02 are complete.

## Current implementation (not a claim of completion)

- Active restart: resume.py selects/validates LATEST and prepares a fresh sibling segment; live_run.py/cli.py launch it with an execution lock; checkpoint_restore.py restores the learner before listening, without an initial temporary publication. checkpoints.py supplies operational integrity checks.
- Learner restore and CPU tests cover networks, both optimizers, replay arrays/order/RNG, counters, current/pending policies, admission/completed transaction/released reception histories, rollback and duplicate prevention.
- Native/original-solver hooks restore allocation/history/PI/wall/volume state and enter the pending tail. These compile; connected solver behavior is unverified.
- restart_validation.py is TEST/QUALIFICATION tooling, NOT part of live-resume: exact comparator and shared solver-budget ledger. The optional row hook also exists. A complete external qualification supervisor is still missing.
- Known comparator defect: changing replay episode base_actor_version can still report exact equality. Meaningful replay/history metadata need explicit comparison, with narrow identity-dependent exclusions.
- Identity enforcement before launch and connected failure tests remain incomplete. The combined compile-only receipt's learner-source hash is stale after later Python changes.
- CFD usage: 0 started steps / 0 seconds in evidence/task027/solver-budget.json. No actual-solver acceptance comparison has passed or failed. All parent acceptance criteria remain unchecked.

## Required restart behavior

Resume only committed LATEST; never scan/fall back to another checkpoint. Discard ALL post-checkpoint work, including partial episodes and newer admission/learning/publication effects. Preserve the original endpoint; completed-run extension and mid-episode accumulator restoration are unsupported.

Validate component integrity, configuration, artifacts, source/build/software identities, state consistency and matching flow restart BEFORE launching either managed process. Report failing components and expected/actual identities. Restore exact loaded bytes/dtypes without conversion. Use a fresh sibling segment, stable persistent run identity, recorded parent checkpoint/segment, fresh connections and finite deadlines; never modify previous outputs or reuse abandoned segments.

The saved solver position is post-collection-pre-pressure-filter-tail-v1, not an ordinary next-step startup. Allocate first; after temporary initialization reload flow and wall/PI histories, reconstruct PI force without another controller update, load wall samples after the clearing history hook, then load prepared volumes including the old-policy first RHS and exact time_prev. Finish the captured step tail once before activating the saved pending policy at the original next tracking index. No extra old-policy advance, repeated collection/update or repeated filter tail.

Reject missing/corrupt/incompatible/completed checkpoints, occupied ports and concurrent ownership without fallback, unrelated process termination, uncertain lock stealing or automatic retry. Post-launch failures stop both managed processes and retain logs/failed segments and the last valid checkpoint. An explicit retry creates another fresh segment from committed LATEST within remaining limits.

## Pinned settings, GPU policy and exclusions

For the qualification scenario, pin numerical settings, seeds, inputs, checkpoint/diagnostic modes, thread counts, code/build/software environment and the SAME PHYSICAL GPU across baseline/interrupted/resumed executions. Record hardware identities and verify the qualified environment. Only socket addresses/ports, generated segment paths, nonnumerical console verbosity, scheduler/job metadata and finite supervision timeouts within limits may change; record changes. Input relocation is unsupported.

General training resume MUST permit a different compatible GPU: changing physical UUID alone must not reject resume. Implement this permission in TASK-027, not merely document it as a future possibility. Retain checkpoint/build/software checks and GPU availability/memory checks; document and enforce the minimum GPU capability required by the pinned solver/build rather than treating any GPU as compatible. Allow selection of the replacement GPU (index/device visibility); record previous/current identities and selection changes in segment lineage. Emit a clear warning that continuation on another GPU is not covered by this task's same-GPU numerical evidence and identical subsequent numerical results are not guaranteed. Loading saved state must still preserve bytes/dtypes exactly.

Enforce same physical GPU in the QUALIFICATION SUPERVISOR for the agreed exact baseline/interrupted/resumed experiment, not as a permanent runtime UUID restriction. The current runtime UUID rejection is a remaining implementation change. CPU tests must cover accepting a compatible replacement despite different UUID/selection, warning/lineage, rejecting unsupported devices and keeping other identity checks strict; account for permitted device-selection environment changes without broadly ignoring the environment. No additional cross-GPU CFD scenario, numerical-equivalence claim or resource allowance is required or authorized.

Resolved decisions: retain prepared schema 2 with exact time_prev and REQUIRED wall samples/order, outer versions unchanged; reject missing continuation content without inference/migration/historical rewriting. Preserve existing pressure-history initialization/filter behavior (docs/task027-pressure-history-gap.md): no correction, field exclusion or waiver for measured divergence. For independent-run comparisons only, exclude exactly state/rng/{python,numpy_global,torch_cpu}, report exclusions and retain integrity checks. Strict default comparison and exact restore/next-draw checks keep all RNG states. No new startup seeding.

## Exact acceptance experiment (one scenario only)

Use fresh matching TASK-023/TASK-025-derived configurations and retained mesh/flow/actor/reference inputs, numerical settings, tracking/seeds and smoke learner settings. Four episodes, four steps per episode, checkpoint interval 2; same final implementation for all executions. Historical baseline results are not a substitute.

1. Generate a NEW uninterrupted 16-step baseline.
2. In a separate persistent run, commit episode-2/step-8 checkpoint. Interrupt episode 3 after confirmed collection of at least one tracked row and before completion, using the row event, not timed sleep. Do not create a newer checkpoint on interruption.
3. Resume LATEST into a fresh segment for the remaining 8 steps, ending at the original four-episode endpoint.
4. Prove partial rows were not admitted, no learning was duplicated, and continuation/final checkpoint match the reference numerically. Compare meaningful replay/history metadata too, excluding only documented execution-dependent identities/accounting.

Exact loaded state and next CPU draws/samples/updates/policies must match. Solver comparison initially requires exact numerical agreement across conservative/prepared fields, wall/PI and pressure history; report first divergence and maximum absolute/relative differences. ANY failed numerical acceptance comparison must be reported and stop further acceptance work pending user review. No post-hoc tolerance selection: any proposed tolerance requires agreement before a new comparison. Short-run agreement is not long-run or physical validation. No separate clean-boundary scenario or stop-after-checkpoint feature.

## Resources and source boundary

Shared ALL-execution cap: at most 39 started CFD steps, including failures/discarded work and conservatively counted interrupted started steps; at most 300 s/invocation and 900 s aggregate solver execution. Reserve worst-case work before launch; no automatic retries. Fresh compatible idle GPU checks with >=8 GiB free; host allocation 8 GiB; disk reservation 10 GiB; new diagnostic/log output <=1 GiB beyond checkpoint reservations. CPU checks: one numerical thread, CUDA hidden, <=300 s/command and 2 GiB target RSS. Builds: <=2 jobs, <=1800 s each, <=5 GiB new files. Expanded resources/long runs require explicit approval. Confirm suitability before execution; prior GPU queries are not reservations.

Authorized original training root: /mnt/cissnei_data1/hcairney/PyCharLES_SGS_HC_MOD/charles_sources/CharLES_Save_newNudging_BL_TensorSGS; base revision 9fe3c97936b95f92890447e5db9c844c396a09c6; changes under src/BFM_RL_HC_TEST. Preserve unrelated edits. Combined scripts/solver_patches/task-027.patch already includes BOTH subtask patches; do not double-apply. Reverify current source/patch/build identities, rebuild matching adapter/solver and pin the final ORIGINAL implementation for qualification/training. build/task026-solver and historical run pins are stale. All other reference projects/legacy smarties remain unchanged. Keep other project changes local to channel_sgs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Before either process launches, latest-only resume validates checkpoint integrity and state consistency, configuration/artifact/source/build/software identities and matching solver restart; rejects unsupported/completed state; preserves the endpoint and pinned settings with only the documented operational changes. General runtime resume permits a different compatible GPU despite changed UUID/selection, with enforced documented build-capability/resource checks, warning and old/new lineage; other identity checks remain strict. CPU tests cover accepted/rejected devices and permitted selection changes. Same physical GPU is enforced separately for qualification.
- [ ] #2 Restore reconstructs learner/optimizers/replay arrays and metadata/order/RNG/counters/policies and completed histories in a fresh sibling segment with stable persistent identity and fresh connections/deadlines. Connected solver recovery restores allocations/histories/PI/wall/prepared state and executes the captured tail exactly once before pending-policy activation.
- [ ] #3 All post-checkpoint work is discarded with no partial episode admission, stale newer history or duplicate update. Deterministic CPU tests cover interrupted reception/admission/learning/publication, checkpoint publication and restore-startup failures.
- [ ] #4 Exact restored-state and deterministic CPU continuation checks pass. Qualification comparison detects meaningful replay/history metadata differences as well as learner/solver arrays and reports first/max field differences; independent-run exclusions remain narrow and explicit. Every failed numerical acceptance comparison stops work for user review; new tolerance comparisons require prior agreement.
- [ ] #5 The specified fresh 16-step/four-episode baseline is compared with a separate run interrupted during episode 3 after committed step 8 and confirmed partial rows, then latest-only resume8. Discarded work, no duplicate learning, original endpoint and continuation/final checkpoint agreement are evidenced within <=39 total started steps and all time/output limits; no extra scenario.
- [ ] #6 Connected failure tests prove corrupt/missing/mismatched state, occupied ports and concurrent execution are rejected without fallback, unrelated process termination, lock stealing or automatic retry; both managed processes stop on post-launch failure, failed segments/logs and valid checkpoint survive, and explicit retries use fresh segments.
- [ ] #7 Document supported guarantees/exclusions, operational changes, failure messages, exact launch/resume/qualification commands and resource ledger. Clearly separate runtime restart from qualification helpers, same-GPU exact validation from permitted compatible-GPU resume without cross-GPU numerical-equivalence evidence, and implemented/CPU-tested/solver-tested/blocked checks.
- [ ] #8 Fresh baseline/interrupted/resumed executions derive from retained TASK-023/025 inputs and settings and use verified matching final code/build/software/numerical/diagnostic settings and the same physical GPU. Fresh directories preserve historical evidence; historical baseline results do not substitute.
- [ ] #9 The designated original training source includes both completed subtask changes and all parent restart hooks, preserving unrelated edits and original pressure behavior, with reproducible combined changes and final source/build identities. Matching adapter and original solver are rebuilt as needed, qualified and supplied for training, not only a temporary mirror.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Remaining work, in order (do not reimplement completed slices):
1. Recheck the working tree, completed subtask integration and current handoff. Fix comparator coverage with test-first regressions for meaningful replay metadata and completed histories; retain narrow documented identity/RNG exclusions and strict restore checks. Do not move qualification helpers into the runtime restart path.
2. Finish required identity and semantic-state validation before either child launches. Add connected corrupt/incompatible/completed/startup-failure tests, lock inheritance/concurrent ownership, cleanup, previous-output/checkpoint preservation and fresh retry-segment checks. Implement general resume permission on a different compatible GPU with capability/resource checks, explicit warning and old/new identity/selection lineage; replace blanket UUID rejection and handle permitted device-selection environment changes without weakening other identity checks. Add CPU acceptance/rejection/warning/lineage tests. Enforce same UUID separately in the qualification supervisor; no cross-GPU CFD experiment.
3. Verify full native restore ordering and episode/policy provenance beyond host-loader/description tests: histories and PI, wall cache, prepared arrays, tail once, then pending activation. Preserve existing pressure behavior. Run bounded CPU checks; compilation alone is not solver verification.
4. Connect the finite external row-acknowledgement/interruption supervisor, conservative started-step/time/output accounting, cleanup, comparison reports and stop-for-review handling around existing primitives. No automatic retry or extra scenario.
5. Only when 1-4 are ready: rebuild as needed, regenerate final matching original-source/build/learner/environment identities, prepare fresh TASK-023/025-derived runs and verify resources. Execute ONLY the specified baseline16 + step8/partial-episode3 interruption + resume8 scenario within the shared ledger. Report/stop after any failed numerical acceptance comparison.
6. Record exact commands/results and supported restrictions, distinguish implemented/CPU-tested/solver-tested/blocked, reconcile outdated documentation, and ensure new source/tests/patches are included in the handoff. Review acceptance criteria individually; do not mark solver or long-run gates passed from CPU tests or compilation.

Continuation approved by user: preserve the existing implementation and use test-first CPU slices. First make replay/history comparison exhaustive with a field-level exclusion contract; then complete prelaunch semantic/source/build/software checks and compatible-GPU policy, connected process-failure tests, and bounded qualification supervision. Derive supported GPU targets from the actual build. No CFD before prerequisites are verified; ask the user before proceeding on any unclear requirement and stop on any failed numerical acceptance comparison.

Approved continuation after v1 prelaunch failure: (1) reproduce existing-lineage/resolved update failure with CPU regression and fix updates only within the unused current segment, preserving previous records; (2) add tested evidence-bound ledger reconciliation for the confirmed not-started v1 execution, preserving its original charge/history and existing time charge; (3) pin final implementation, prepare fresh v2 inputs and explicitly retry the same single scenario once within unchanged limits; (4) stop on any failed numerical acceptance comparison or unclear requirement and record exact results. No automatic retries or reuse of v1 paths.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Current evidence and entry points

- Main implementation handoff/earlier exact commands: docs/task027-startup-progress.md. Earlier chronology and original task snapshot: docs/task027-history.md and docs/task027-progress.md. This task is the current requirements/remaining-work source of truth.
- Existing broader CPU evidence: 1537 passed / 182 optional skips in two bounded parts; later RNG regression 48 passed. Audit in this conversation reran 56 focused tests: all passed in 54.12 s. These are not actual-solver integration evidence.
- Audit command (LD_PRELOAD=/home/hcairney/miniforge3/lib/libstdc++.so.6; OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1 CUDA_VISIBLE_DEVICES=''): timeout 300 .venv/bin/python -m pytest -q tests/test_restart_validation.py tests/test_checkpoint_restore.py tests/test_checkpoint_rollback.py tests/test_resume_startup.py tests/test_resume_segments.py tests/test_native_restore_startup.py tests/test_checkpoint_volume_restore.py tests/test_checkpoint_row_hook.py
- Audit reproduced a comparator FALSE POSITIVE using temporary synthetic checkpoints: replay/episodes/0/info/base_actor_version changed 0->1 and resealed, strict comparison still exact=True. Fix metadata coverage before qualification; this is not a failed CFD acceptance comparison.
- Six original training source files and executable matched scripts/solver_patches/task-027-identities.json at audit. Original executable SHA256 3d6a0aa4b8007aa737071dc8f6a8d788f9589795edc72962a2f88cf2a725fe38. Recorded learner-source pin is stale; regenerate final pins after remaining changes, not blindly reuse receipts.
- Current code has significant uncommitted/untracked TASK-027 implementation files; inspect and preserve them rather than starting over. No source change, build or solver execution was made by this task-specification cleanup. All parent AC/DoD remain unchecked; CFD usage remains 0 started steps / 0 seconds.
- Latest user decision supersedes the earlier deferral: TASK-027 must PERMIT general training resume on a different compatible GPU, warning and recording identity/selection changes without promising identical numerical continuation. Same physical GPU remains required only for the exact qualification experiment. Compatibility/capability and resource checks remain; document the supported minimum required by the pinned build. Add bounded CPU policy tests, not another CFD scenario. This update records requirements only; runtime UUID rejection is not yet changed.

User approved proceeding with TASK-027 implementation in this conversation, requiring clarification before proceeding whenever requirements become unclear. Initial review only: no tests/builds/solver starts yet; existing modified/untracked implementation preserved.

Implementation continuation: exhaustive learner/replay/history metadata comparison and narrow execution-identity/accounting normalization are implemented with failing-then-passing regressions, including the original base_actor_version false positive and actual tracking sequence coverage. Added full temporary CPU-owner restore before either managed child; semantic admission/transaction/reception/publication/provenance/counter checks; exact dtype rejection; preserved caller RNG/no new seeding. General runtime now accepts compatible replacement GPUs with warning and previous/current selection/identity lineage; only CUDA_VISIBLE_DEVICES may differ in build environment. Actual original executable inspected: all33 CUDA units have sm80 machine code plus PTX; supported minimum compute8.0+,CUDA12.4 driver550.54.14+,8GiB free, recorded driver identity strict. Added source/launcher/interpreter pins and --gpu-index. External finite row-event supervisor connected to shared ledger with fresh-segment-only acknowledgement, no retries, qualification-only same-GPU guards, bounded managed descendant cleanup and durable comparison stop-for-review. Docs/restart.md records contracts/commands/exclusions. Final disjoint CPU prerequisite suite1607 passed/182 optional skips (303 in192.37s peak370964KiB;1304 in154.01s peak392400KiB), one numerical thread/CUDA hidden, logs evidence/task027/final-prerequisite-cpu-part{1,2}.log. Adapter/original make checks pass (native unchanged; no rebuild needed). Regenerated combined source/build receipt with the final learner source and intended CUDA visibility4; ordinary pressure behavior remains preserved. Fresh input-only v1 configs/copies hash-match retained TASK-025 inputs; scenario/original-source/port checks pass. No CFD started yet; shared ledger0steps/0s. Proceeding only with the approved single baseline16/interrupted-after-checkpoint8-and-partial-episode3/resume8 experiment after supervisor fresh resource checks. Any numerical acceptance difference stops for user review.

First supervised v1 attempt STOPPED before either managed process: _validate_launch_device calls live_run._write on the already-created fresh-segment lineage.json; _write uses exclusive create, causing FileExistsError. The later resumed resolved.json update has the same create-only issue. No source fix or retry has been made after this discovery. Evidence: evidence/task027/qualification-supervisor-v1.log; qualification-v1/baseline.log; runs/task027_baseline_v1/segments/segment-000000/result.json explicitly records BOTH learner and solver not_started, no child exits, and no learner.log/solver.log exists. Thus actual CFD usage is0 started steps/0 solver seconds; no numerical acceptance comparison ran. The conservative supervisor nevertheless finalized its reservation as16 charged started steps and2.4188047908246517 wrapper seconds in the durable shared ledger (review_required null). Preserve that entry/evidence; do not silently reset or adjust it. Baseline/interrupted v1 preparation paths are consumed/stale after any implementation fix and must not be reused. Asked user for clarification/explicit approval before proceeding: fix the fresh-segment metadata update using CPU regressions with pre-existing lineage/resolved files, reconcile the proven prelaunch zero-step charge with an auditable preserved history (without expanding39-step cap), and perform one explicit fresh v2 attempt of the same approved scenario. No automatic retry. Task remains In Progress; parent criteria remain unchecked; CPU1607pass/182optional skips and compile-only receipts do not establish actual solver recovery.

User explicitly approved all three proposed items after clarification: metadata update fix/tests, auditable correction of proven prelaunch16->0 step charge, and one explicit fresh-directory retry with39-step limit and exact-comparison rules unchanged. Neither managed process started in v1; approval does not waive any measured numerical difference or authorize extra scenarios.

Approved v2 continuation implemented/tested. Metadata updates now atomically merge the existing current-segment lineage/resolved documents, retain prior fields, and reject started/failed segments; ordinary creation remains exclusive. Regression reproduced FileExistsError before the fix. Added connected fake-child baseline/resume launch tests using real prepared files, failed-replace preservation and old-segment rejection. Added tested SolverLedger.reconcile_not_started: requires explicit approval and hash-bound not_started evidence, preserves original entry/time plus exact archived ledger bytes, appends correction and validates effective totals/evidence. Applied only approved v1 index0 correction: effective0steps; original16-step entry and2.4188047908246517 conservative seconds retained. Receipt evidence/task027/prelaunch-v1-correction.json; archive .ledger-correction-000000-before.json hash94829cc26e93feb7d9ebd1d02152e077d21af00eb79d54139a9157d52d6dcbcb. Explicit --approved-prelaunch-retry gate rejects unapproved/positive/unresolved/review-blocked history. Full bounded CPU suite1621 passed/182 optional skips:317 in173.95s peak370752KiB and1304 in128.23s peak392376KiB; logs v2-final-cpu-part{1,2}.log. V2 fresh input-only configs/human copies generated from reverified retained hashes; v1 remains untouched. Adapter/original build checks passed, native unchanged; final source/build receipt regenerated and patch/pressure-preservation checks pass. V2 settings/ports/zero-step-approved-ledger checks pass. Next action is the single explicitly approved v2 scenario with fresh resource checks, unchanged39steps/300s each/900s aggregate and stop-for-review numerical rule. No v2 managed process/CFD has started yet.

Approved v2 retry STOPPED during baseline shutdown; no further retry or code fix attempted. Metadata fix worked and actual original solver completed16 baseline steps, all four episode/learning/publication acknowledgements, valid checkpoint-000002 at2000008 and final checkpoint-000004 at2000016, plus final ordinary restart. Read-only integrity checks pass both checkpoints and completed.json exists. Supervisor _output_bytes rejects all symlinks and therefore rejected normal solver/sles -> result.02000016.sles created by CharLES at final output. It terminated launcher during shutdown; terminal result is interrupted, both managed children stopped (solver1, learner-15); GPU4 returned idle. Evidence qualification-supervisor-v2.log, qualification-v2/baseline.log, runs/task027_baseline_v2/segments/segment-000000/{result,events,learner,solver,completed}. No interrupted trajectory/resume/numerical acceptance comparison ran; this is operational, not measured divergence. Durable ledger correctly charges16 actual started steps and87.99412211216986 conservative wrapper seconds (v2 85.57531732134521 plus preservedv1 2.4188047908246517); v2 real work must not be corrected away.23 steps remain under39. A fresh complete baseline16 + partial-episode interruption10 + resume8 needs34 more =50 cumulative, requiring explicit cap increase; changing supervisor also changes project source pin. Reusing v2 would instead require explicit source-pin and clean-shutdown exceptions, not currently approved. Asked user before proceeding: narrowly allow only known within-segment solver/sles link to its regular local result.STEP.sles target, count target once/reject other links, then one fresh full attempt with cumulative cap50 and all time/output/exactness constraints unchanged. Full receipt/current handoff docs/task027-v2-results.md. Task remains In Progress, actual restore unexecuted; no parent acceptance criterion checked.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @openai
created: 2026-10-31 18:53
---
TASK-026 handoff: capture implemented/CPU verified; see docs/checkpoint-solver-audit.md and docs/checkpoints.md. Saved position is post-collection-pre-pressure-filter-tail-v1: old-policy first RHS is already prepared; volume pressure average is companion-only; wall histories are in flow.sles but startup RHS rebuild updates them again. Restore must allocate then reload matching histories/prepared arrays, restore PI effective force without a new update, execute the pending captured-step tail once, then activate the saved pending policy at next_tracking_index. Use a fresh sibling execution segment and fresh sockets/deadlines; preserve run identity, replay order/RNG, optimizers, completed transaction history and original endpoint; completed-run extension unsupported. No production resume CLI or solver equivalence is implemented. Final CPU1433 pass/182 optional skips, local binary compiles; GPU/CFD was NOT executed. Proposed separately approved baseline16 + interrupted8 + restored8-step comparison, prerequisites/budgets/commands are documented. This comment does not start TASK-027 or authorize solver runs.
---
<!-- COMMENTS:END -->
