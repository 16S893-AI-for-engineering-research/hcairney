---
id: TASK-016
title: Implement validated duplicate-safe episode admission
status: Done
assignee:
  - '@openai'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-28 02:48'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-014
  - TASK-005
references:
  - implementation_plan.md
type: task
ordinal: 16000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.1. Source: implementation_plan.md §§5–6, and §8 Stage 4.

Replay must never learn from incomplete, conflicting or differently defined episodes. Own validation and exactly-once admission, distinct from later exactly-once update transactions. Initial delivery is offline: copy completed solver packages into Python-owned storage, validate the copied contents, and register acceptance durably. Reuse existing package/scoring validation rather than introduce competing definitions. Exclude replay sampling/optimization, live transport implementation and full training checkpoint/restart recovery.

Use one Python admission owner and a local SQLite admission register through the standard-library sqlite3 module. The register stores acceptance metadata, not episode rows or replay. Require independently established learner compatibility settings and reject objective mismatches; no return relabeling in this task. Keep core validation/admission rules reusable for later direct live delivery without mandatory episode-file writes/copies.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Only complete successful episodes with matching hashes, chunks, row counts, schemas and provenance are admitted. Observation/action, mapping, reference and objective definitions match independently established learner settings; different compatible behavior-policy snapshots remain allowed.
- [x] #2 Local-bin/global equal-bin/global-volume labels agree with validated final statistics, with absolute/squared error supported through matching run configuration; every supported observation layout is accepted correctly. The validated handoff specifies label alignment for selected cells repeated across collection times.
- [x] #3 Repeated identical delivery admits once; conflicting retries, failed/incomplete episodes, malformed rows and incompatible return definitions are rejected. Episode identity is the explicit (environment_id, episode_id) pair; identical/conflicting contents are distinguished by validated content identity, not paths or filenames.
- [x] #4 Bounded synthetic CPU tests cover success and rejection paths without live CFD, including reopened-register duplicate/conflict checks and interrupted-copy/registration handling. No return relabeling is implemented: aggregation/error mismatches with the configured objective are rejected rather than converted.
- [x] #5 Summary v1 labels reconstruct from volume-weighted bin observed/reference means with bin-level normalization/error; fixed reference/floor/unit/population/mapping/boundary identities match independently expected artifacts. Unsupported rescoring/rebinning is rejected even if payload hashes were recomputed.
- [x] #6 A single Python admission owner uses a durable local SQLite register with unique episode identities and all-or-nothing registration. Reopening the register preserves duplicate/conflict protection. Admission history is independent of later replay eviction; the register stores metadata, not episode rows. Verify standard-library sqlite3 availability in supported Python environments; no new third-party dependency or database server is required.
- [x] #7 Offline admission copies packages into Python-owned storage without modifying solver output, validates copied contents before acceptance and exposes no partial/failed episode. Define safe publication and reconciliation of interrupted copies/register writes so incomplete storage cannot become accepted and retries remain safe; retain integrity checks on later reads.
- [x] #8 Provide an accepted-episode record/interface for TASK-017, including episode/content identities, data access and scoring/label identity. Identical retries return the existing accepted record without a second insertion. Separate file acquisition/storage from reusable validation/admission rules so TASK-021 can later deliver bounded live contents without a mandatory disk round trip; do not implement live transport or replay here.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse TASK-014 package validation and TASK-005 scoring; add a bounded contents interface shared by directory and in-memory input, preserving existing readers.
2. Test-first add independently configured admission rules, immutable accepted metadata and row-aligned labels; reject objective/observation/action/fixed-artifact mismatches without relabeling.
3. Add one sequential Python owner, SQLite metadata-only register and owned offline staging/publication with fsync, validation before registration, orphan reconciliation and integrity checks on reads.
4. Exercise all layouts/objectives, duplicates/conflicts after reopen, corruption and interrupted copy/publication/registration with tiny CPU fixtures; document API, serialized settings, storage retention and recovery limits.
5. Run bounded CPU regression and sqlite3 availability smoke; finalize with exact results and successor handoff. Budget <=300s per command, <=10min test execution, one numerical thread, tiny inputs; no GPU/CFD/long runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TASK-005 handoff: validate summaries against the independently established run scoring_contract(mapping, reference), never the incoming summary contract itself. Reconstruct labels from bin-profile observed/reference weighted sums, volumes/counts under docs/returns.md summary v1. Only explicit same-fixed-contract absolute/squared or local_bin/global_equal_bin/global_volume changes are supported; persist selected settings/new label identity. Reject reference/floor/units/population/bin relabeling and rebinning, including rehashed payloads. Global-volume comparisons require unchanged partition. No admission implementation performed.

User-approved clarification (requirements only; supersedes optional relabeling language in the historical TASK-005 handoff above):

Purpose and ownership
- Admission is the gate from completed episode contents to trustworthy training data. Reuse src/channel_sgs/episode_artifacts.py and src/channel_sgs/returns.py after reviewing current code and prerequisite handoffs; audit internal consistency versus independently expected learner compatibility. Hashes establish consistency, not authenticity or proof of solver arithmetic.
- One Python component owns admission and processes requests sequentially. Concurrent admission owners/workers are not required; database uniqueness remains a safeguard.

Durable identity and register
- Use explicit (environment_id, episode_id) plus validated content identity. First valid delivery returns accepted; identical retry returns already accepted with the existing record; conflicting same-ID contents are rejected. Paths, filenames and policy hashes do not replace episode identity.
- Use a local SQLite database through Python's standard-library sqlite3 module. It is a small durable acceptance history, not a database of episode rows and not replay. No new third-party dependency or database service; verify availability in supported Python installations and document the requirement.
- Duplicate protection must survive closing/reopening the register. Do not erase acceptance history when TASK-017 evicts data from replay. Keep registration all-or-nothing and define interruption-safe ordering/reconciliation across copied-package publication and database registration.
- The accepted register is authoritative for admission, but does not by itself restore replay contents, model/optimizer state or completed training updates. Returning the existing accepted record must not force later recovery to discard it. Full checkpoint/restart behavior remains later work.

Offline storage now; direct live delivery later
- Initial offline path: completed solver files -> Python-owned copy -> validation of copied contents -> durable admission -> TASK-017 bounded in-memory replay. Preserve original solver output. Partial copies, failed validation and orphaned staging output must never be sampleable; define cleanup/retry behavior. Treat published accepted content as fixed and preserve integrity checks on subsequent reads.
- Avoid coupling core admission rules to directory-only input. Later intended path: solver -> bounded live messages -> validation -> admission -> in-memory replay, without mandatory episode files and copy/read cycles. TASK-021 owns transport; no live implementation is included here. A small durable admission-metadata write is distinct from archiving all episode rows.
- Live-only in-memory episode data can be lost on a crash; checkpoint/resend/restoration policy is explicitly deferred. Do not make a permanent full-episode archive mandatory to solve admission. Offline retention/disk ownership settings must be documented without claiming full recovery.

Compatibility and labels
- Match independently established learner observation/action and fixed scoring contracts; compatible policy snapshot diversity is expected. Require the run's configured aggregation/error and objective identity. No relabeling now, including otherwise mathematically supported same-contract aggregation/error conversions. Existing return utilities may retain those capabilities; admission must not invoke them to silently or explicitly convert an incompatible objective.
- Global-volume/absolute remains the default. Separate runs can choose any supported aggregation/error combination. Reconstruct labels from full-population summary v1, never tracked rows; preserve fixed reference/floor/units/population/bin identities and reject rehashed incompatible payloads.
- Make repeated-row label alignment explicit: the current package validator returns labels for selected cells, while each selected cell can appear at several collection times.

Execution boundary
- This update records the agreed specification only. No code implementation, tests, acceptance verification or solver/GPU/CFD execution is authorized or claimed by this update. Keep To Do and all checks unchecked. Routine details (SQLite schema, directory naming, error messages, bounded CPU-test budget) may be resolved and documented during eventual implementation; no further scientific/architectural decision currently blocks it. New GPU/CFD runs are not expected to establish admission behavior.

Implementation authorized by the current user request and complete; historical requirements-only/no-implementation notes above describe the earlier clarification session, not this execution. Reviewed TASK-005 and TASK-014 handoffs/current code. Routine implementation choices stayed within the approved design; no further clarification was needed.
Changed paths: new src/channel_sgs/admission.py, tests/test_admission.py, docs/episode-admission.md and docs/episode-admission-validation.md; updated src/channel_sgs/episode_artifacts.py, docs/episode-artifacts.md, docs/verification.md and README.md. Evidence and final source hashes: evidence/task016/. No solver/reference-project/legacy smarties edits or GPU/CFD runs performed.
Resolved contracts: independently constructed scoring_contract(mapping,reference), independently resolved learner observation/action contract and source precisions; exact critic schema/coordinate and configured returns required, all ten observation pairings/all six objectives supported with no admission relabeling. Defaults global_volume/absolute. Serialize complete admission settings and resolved independent reader budgets in SQLite settings; reject reopening with changed settings. Validated artifact_identity is semantic content identity (manifest/chunk hashes, not paths; pending evidence is not row/scoring identity). Terminal labels are selected-cell ordered and repeat at each recorded collection index; iter_labeled_rows uses row_index modulo selection_count. Package validation now also checks post-step temporal convention/duration against dt*steps within documented accumulated binary64 roundoff.
One sequential Python owner per trusted local root; parent must exist. SQLite standard library only: DELETE journal, synchronous=EXTRA, unique environment/episode pair, transactional metadata-only insert and root fsync. No rows/labels/replay stored in DB. Offline copy -> file/staging fsync -> full copied-package/learner validation -> fixed package publication and directory fsync -> registration commit/fsync -> response. Reopen deletes abandoned staging and unregistered publications, never promotes orphan data. Missing/corrupt accepted data fails closed without erasing history; explicit repair/full recovery deferred. Exception after publication before register requires close/reopen reconciliation before retry. Lost acknowledgment after commit returns original record on retry.
AcceptedEpisode/AdmissionResult plus owner.get/read/iter_labeled_rows are TASK-017 handoff. DirectoryContents and immutable-byte MemoryContents share existing validator/streaming reader. admit_contents validates/registers without episode files/archive; caller retains/resupplies direct contents. Identical retries preserve original accepted record/storage choice, including offline-after-direct retry. Offline archives retained indefinitely with per-episode limits but no total-disk quota or automatic eviction. Never delete acceptance history for later replay eviction. No replay, optimizer/update deduplication, live transport, checkpoint recovery or permanent archive mandate implemented.
Budgets declared before work: <=300s per CPU command, <=10min total test execution, one numerical thread, tiny synthetic inputs; all within budget. Baseline: OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 .venv/bin/python -B -m pytest -q -p no:cacheprovider tests/test_episode_artifacts.py tests/test_rows_writer.py tests/test_returns.py =>81 passed/8.30s. Test-first missing admission API reproduced; rehashed wrong duration rejection then implemented. Final focused same pytest command with tests/test_admission.py =>100 passed/2.05s. Full local command: LD_PRELOAD=/home/hcairney/miniforge3/lib/libstdc++.so.6 OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 .venv/bin/python -B -m pytest -q -p no:cacheprovider =>839 passed/182 existing opt-in native skips/20.86s. Clean wheel: OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 bash scripts/check_isolation.sh =>exit0,762 passed/211 optional skips/6.06s; checkout/home/mnt/solver/GPU/network hidden in test sandbox. pip check, AST parsing and git diff --check pass. Raw commands/results, assertions and hashes in docs/episode-admission-validation.md and evidence/task016/.
Verified stdlib sqlite3 on Python3.13.13/SQLite3.53.0 and Python3.11.5/SQLite3.26.0: create/commit/reopen/unique-pair rejection; all100 admission tests also pass in isolated Python3.11 wheel. Initial mixed local full suite failed84 admission imports because torch loaded old system libstdc++ before Conda SQLite/ICU (CXXABI_1.3.15 missing), not because sqlite3 was absent. Preserved failure log; scoped LD_PRELOAD of this Conda environment C++ runtime fixes both final full suite and torch-then-sqlite import smoke. No machine-specific path embedded in package. Clean system Python needs no workaround.
Implemented and small deterministic CPU verified. No blocked in-scope check; no long-run/GPU/CharLES/CFD/scientific/physical/live/replay/full-recovery verification claimed. Storage failure injection and real SQL rollback are not hardware power-loss certification. No deferred expensive run applies, no long configuration/checkpoint/launch/resume is claimed; any future expensive work requires explicit approval and owning-task configuration/commands/resources/artifacts/pass-fail handoff. TASK-017/TASK-021 remain unstarted; no later milestone gate passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented independently validated episode admission with a metadata-only durable SQLite register, interruption-safe owned offline copies, reopened duplicate/conflict protection, direct bounded-content admission without mandatory archives, and accepted-record/row-aligned label APIs for TASK-017. Verified100 focused CPU tests,839 full local CPU tests and762 clean isolated Python3.11 wheel tests; standard-library SQLite available on Python3.11/3.13. Documented local Conda/PyTorch runtime setting, exact commands/evidence, storage/retention assumptions and recovery limits. No GPU/CFD/long-run execution or later milestone claim. Contracts/handoff: docs/episode-admission{,-validation}.md.
<!-- SECTION:FINAL_SUMMARY:END -->
