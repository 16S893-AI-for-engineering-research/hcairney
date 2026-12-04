---
id: TASK-075
title: Clean-rebuild and CPU-test merged main on TXE1
status: Done
assignee:
  - '@pi'
created_date: '2026-11-09 08:08'
updated_date: '2026-11-09 09:15'
labels: []
dependencies: []
ordinal: 76000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User authorizes rebuilding original checkout after merge 2e30099, overriding development-only build restriction for this work. Preserve sibling worktree, shared environment and historical runs. No solver execution, GPU tests, training or pushes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Existing canonical artifacts and build settings are backed up with verified hashes before cleaning
- [x] #2 Merged native libraries and canonical solver are clean-built with documented TXE1 settings and inspected
- [x] #3 CPU regression results, skips and remaining approval-gated checks are recorded
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect Git, paths, imports and jobs. 2. Back up artifacts and settings outside checkout. 3. Clean-build in CPU-only debug-gpu allocation. 4. Configure CPU test fixtures and run regressions, stopping on failures. 5. Record build identity and remaining checks.

6. Approved quota-safe retry: inspect quota, archive/verify/remove only earlier owned node-local test scratch, use documented tmp_path_retention_policy=failed with short fresh scratch, monitor storage and preserve remaining fixtures before owned cleanup.

7. User approved test-only /proc observation fix and focused plus remaining tests, NOT full-suite repeat. Add deterministic disappearance regression, demonstrate expected red in CPU allocation, fix only test observation, verify stopped/running/error cases. Select remaining node IDs by subtracting prior JUnit passed/skipped results, adding complete focused live-fault module and five omitted CPU field-writer cases. Configure original CHANNEL_SGS_CHARLES_SOURCE, retention cleanup and pinned host fixtures; stop on unexpected failure.

8. User approved excluding historical-output absence test for this validation run and disabling fail-fast. Run exact 156 not-reached node IDs with --maxfail=0, no retries or numerical changes; aggregate failures and preserve logs. Exclusion is run-specific, not a permanent skip or source change.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Stopped before any build command: CPU-only debug-gpu allocation 6198111 on d-7-5-2 was granted, but step 6198111.0 could not launch: "Slurmd could not connect IO" (CANCELLED 0:53). No fallback/retry attempted. All backed-up original artifact/settings hashes still match. Backup and logs: /home/gridsan/hcairney/ALD/channel_sgs-rebuild-backups/20261109T080842Z-2e30099. Original Python imports verified; no pre-existing Slurm jobs or local solver processes found; sibling clean at 33f1c6a. No tests executed. Backlog CLI automatically commits task records; solver/application source is unchanged.

User approved retry via sbatch after Slurm IO launch failure. Rechecked no active jobs and unchanged original artifacts. Same CPU-only debug-gpu allocation and original checkout paths; log files outside checkout; stop on first build/test failure.

Batch retry 6198116 on d-7-5-2 succeeded in clean rebuilding native archives and canonical solver with documented toolchain and explicit original checkout paths. Executable SHA256 3b3c450a47ec7e37cf1697c3b9a2ce4ea4a891cc749631412ead4f90073c84a9. ldd resolved all dependencies; cuobjdump lists 35 sm_70 ELF and 35 PTX units. CPU suite stopped at first failure: 566 passed, 20 skipped, 1 failed in 612.64 s. Failure test_cma_campaign.py::test_controlled_partial_generation_interrupt_and_resume[5-2]: long external pytest basetemp exceeded native diagnostic output path limit. No numerical/code/test weakening or retry after failure. 4 real-solver skips and 16 CMA C-bridge fixture skips (GPU-bearing fixtures deliberately unconfigured). Remaining suite not reached. Proposed next step: user-approved fresh CPU batch test allocation with short unique /tmp basetemp and logs/XML in backup evidence directory. Complete report: /home/gridsan/hcairney/ALD/channel_sgs-rebuild-backups/20261109T080842Z-2e30099/REPORT.md. Task remains In Progress.

User approved rerunning CPU suite with short unique /tmp basetemp, keeping persistent logs/XML outside checkout. No rebuild or code/settings changes. Reverified built artifact hashes, no active user jobs, and clean sibling. Same CPU-only debug-gpu batch allocation; stop at first unexpected failure.

Approved short-path CPU retry job 6198137 on d-7-5-2 stopped at first unexpected failure: 436 passed, 4 real-solver skips, 1 failed in 39.98 s. Failure tests/test_checkpoint_restore_validation.py::test_invalid_saved_learner_rejected_before_launch[missing_moment-critic], OSError errno 122 Disk quota exceeded writing /tmp/sgs.TwFgKj/t/.../array-00008.npy. No evidence of numerical/assertion failure; node-local temporary storage quota blocked test setup. No deletion, weakening, changes or additional retry. Built artifact hashes reverified unchanged; sibling clean; no active jobs. Logs/XML/accounting in backup directory cpu-short-6198137. Full regressions remain incomplete. Need storage/quota investigation and sufficient short-path test scratch before another attempt.

User approved documented passing-test cleanup retry. Found sibling has untracked tests/test_analyze_cma_sigma.py; leave untouched. All new scripts/evidence outside checkout. No rebuild or source/numerical/test assertion changes.

Cleanup-enabled CPU retry 6198155 on d-7-5-2: confirmed /tmp quota 24,998/25,000 files (287/512 MiB). Archived/read-verified/hashed and removed only our two previous scratch directories, reducing baseline to 17,670 files / 241 MiB. Used documented tmp_path_retention_policy=failed and short local path. Result 1,618 passed, 78 skipped, 1 failed in 427.76 s. Stopped at tests/test_live_faults.py::test_cleanup_kills_resistant_descendant_even_after_leader_exit[True]: /proc/PID/stat exists check succeeded, read_text raised ProcessLookupError as process disappeared; apparent test observation race. No fix/retry. Remaining scratch archived, verified and removed, final quota back to baseline. Storage sampler ended early on benign du/pytest-cleanup race, so no complete peak measurement claimed. Skips: 4 real solver, 69 CUDA-linked fixtures, 5 optional CPU field writer due omitted CHANNEL_SGS_CHARLES_SOURCE (configure original solver source on next approved attempt). Full suite still incomplete. Artifacts unchanged, no jobs active. Sibling concurrent user changes left untouched. See updated external REPORT.md and cpu-retention-6198155 evidence. Proposed next scope: approval to fix test observation race without weakening assertion, configure field writer fixture and rerun CPU suite.

User-approved test-only fix implemented in tests/test_live_faults.py; no production changes. CPU red job 6198174 demonstrated both controlled disappearing-file cases fail with original observation. Green focused job 6198183: 17 passed in 0.78 s, including both real cleanup scenarios, missing/zombie acceptance, running/sleeping rejection and permission-error propagation. Then external selector excluded previously completed cases (1707 deselected including focused module) and selected 1700 remaining/omitted cases, not a full rerun. Remaining result: 1388 passed, 155 intentionally unconfigured CUDA fixture skips, 1 failed in 369.09 s; 156 selected cases not reached. Five CPU field writer fixtures explicitly configured to original CharLES source now pass. Stopped at test_task049_cases.py::test_eight_cases_change_only_identities_actor_and_training_reward: line39 asserts production run directory absent, but preserved runs/live_Re550_level2_dsm_actor_11bins_txe1 exists (dated Nov5). Historical run was not changed or deleted. No further retry or weakening. Evidence, exact selection and not-reached node lists in external focused-remaining-6198183/. Scratch archived/verified/removed; quota baseline restored; artifact hashes unchanged; no active jobs. Task remains In Progress pending decision about historical-output-sensitive test and final 156 cases.

Final user-approved CPU-only job 6198191 ran exact 156 not-reached cases with --maxfail=0 (no fail-fast): 156 passed in 63.10 s. Historical-output absence test excluded only for this validation by user approval, not permanently marked skipped or counted passed. Cross-checked every node against complete 3407-case collection across prior reports: 3178 unique passes, 228 intentional skips (224 CUDA-linked fixture checks +4 real-solver checks), 1 user exclusion, no missing coverage IDs and no other unresolved failures. Exact per-case provenance in external coverage-summary.json. No full-suite repetition. Current scratch archived/read-verified/hashed/removed; quota baseline restored, no active jobs. Native/solver artifact hashes unchanged. Test-only process-race fix remains uncommitted; no production code, historical run or config edits. GPU fixture checks and real-solver/training approval remain outstanding.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Clean-built merged original-checkout native archives and canonical solver in CPU-only TXE1 allocation; backed up originals with hashes/settings and verified runtime dependencies and sm_70 code/PTX. Fixed pre-existing process-observation test race with deterministic red/green tests. Completed CPU coverage across non-overlapping selected runs: 3178 unique passes, 228 intentional GPU/solver skips, one user-approved historical-output exclusion. No further failures or unaccounted test IDs. Full report and evidence: /home/gridsan/hcairney/ALD/channel_sgs-rebuild-backups/20261109T080842Z-2e30099/REPORT.md. Real solver/GPU checks and training remain separately approval-gated; historical executable config paths unchanged.
<!-- SECTION:FINAL_SUMMARY:END -->
