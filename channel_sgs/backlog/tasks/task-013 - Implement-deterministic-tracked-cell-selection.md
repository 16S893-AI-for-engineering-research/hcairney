---
id: TASK-013
title: Implement deterministic tracked-cell selection
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-27 22:01'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-003
references:
  - implementation_plan.md
type: task
ordinal: 13000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.3. Source: implementation_plan.md §§5–6, 9, and §8 Stage 3.

## Purpose and boundaries
Provide CPU-side deterministic selection of cells whose training observations/actions will be saved, limiting data volume without changing policy coverage or the full scored population. TASK-012 owns all-cell scoring; TASK-014 owns GPU row gathering and bounded episode artifacts. This task depends on the completed mesh mapping, not TASK-012, and can be implemented independently.

## User-approved selection contract
- Default: uniform selection of 128 eligible cells without replacement. Count is configurable and must be a positive integer; reject requests above the eligible population. The value 128 is a starting default, not a validated optimal training-data budget; TASK-014 must consider it alongside recording cadence and storage limits.
- Optional uniform-bin mode uses the same validated frozen mapping as scoring. Treat every declared bin, including the centreline, normally; do not assume 29 or any other fixed bin count. Ordinary uniform selection has no per-bin allocation or balance guarantee.
- In uniform-bin mode, require requested count N >= bin count B. Allocate floor(N/B) to every bin and distribute the N mod B extra slots using a deterministic, seed-derived bin order. Assigned counts must differ by at most one. Select uniformly without replacement within each bin.
- An undersized bin must cause an explicit failure identifying its ID, eligible count and assigned count. Never redistribute slots, silently reduce the request, or relax balanced tracked counts. This is a rule about tracked counts, not a new restriction requiring similar underlying mesh-bin populations.
- Default lifetime is fixed across episodes; also support deterministic episode-wise resampling. IDs remain fixed throughout collection. A new episode draw may legitimately repeat some or all previous IDs.
- Use a dedicated tracking seed, default 0, independent of parameter-noise and replay random state. Derive episode-wise selections from that seed plus stable environment/episode identity; never use MPI rank, execution order or wall-clock time. Document the precise derivation and version the selection algorithm.
- Select globally from eligible persistent mesh IDs, independently of processor count, partitioning or local ordering. Later gathering resolves each rank’s owned subset; do not substitute rank-local indices or run independent per-rank selections. Current eligible population is all physical owned cells, excluding solver halos.
- Save selected IDs in ascending global-ID order. Identical validated inputs and selection identity must reproduce the selection.

## Configuration, saved record and validation
Extend the existing strict configuration system with method, count, lifetime and seed settings. Save a versioned selection record for TASK-014 containing selected global IDs and bin IDs, mesh/mapping identities, algorithm version, method/lifetime, requested and achieved totals and per-bin counts, and seed/derivation inputs including environment/episode identity where applicable. Validate identities and reject duplicate, missing/ineligible IDs and malformed settings or records. A seed alone is not a complete reproducibility record.

## Execution and authorization boundary
This conversation authorizes clarification and task updates only, not implementation or solver execution. Leave the task To Do. Before eventual implementation, review prerequisite handoffs and actual current code and record an explicit bounded CPU fixture/supplied-mesh smoke budget. No GPU or CFD execution is needed to establish this CPU selection contract, and no solver-integration or physical-validity claim follows from these tests. Longer or expensive execution requires explicit approval. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged. Align source-plan/user documentation with these agreed rules during implementation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Strict configuration defaults to uniform without-replacement selection of 128 eligible persistent global IDs, fixed across episodes, with dedicated tracking seed 0. Count is configurable; invalid/nonpositive counts and requests exceeding eligible population fail clearly. No noise/replay random-state coupling exists.
- [x] #2 Optional uniform-bin mode requires N >= declared bin count B, allocates floor(N/B) per bin plus deterministic seed-ordered remainder slots, and samples uniformly without replacement within bins. Counts differ by at most one; any bin below its assigned capacity fails with bin/available/required details, without redistribution or silent count reduction. Centreline is an ordinary bin; bin count is not hard-coded.
- [x] #3 Fixed-run and deterministic episode-wise modes keep IDs unchanged during collection. Resampling uses stable environment/episode identity and a dedicated documented seed derivation, independent of MPI layout, execution order and wall-clock time. Global selection is independent of rank count/partitioning/local ordering, and output IDs are ascending.
- [x] #4 A validated versioned selection record saves selected IDs/bin IDs, mesh/mapping identities, algorithm version, settings, requested/achieved total and per-bin counts, and sufficient seed/episode provenance for reproduction. Mismatched identities, duplicate/ineligible IDs and malformed records/settings are rejected.
- [x] #5 Small deterministic CPU fixtures cover uniqueness, eligibility, repeatability, fixed/episode-wise behavior, independence from noise/replay random draws and rank/local ordering, remainder allocation, undersized-bin failure, N < B rejection, centreline handling and unchanged full scoring population. A bounded supplied-mesh smoke check and runnable configuration/documentation are recorded without claiming GPU gathering or solver integration.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review current mesh/mapping handoff and strict configuration; baseline CPU checks.
2. Test-first global selection API with versioned SHA-256 stream and explicit fixed/episode identity; balanced bins and strict reproducible records.
3. Add strict tracking TOML, explicit CPU select/validate commands, examples and aligned documentation.
4. Run small fixture/regression checks and supplied-mesh smoke; record successor handoff.
Budget: CPU only; each test command <=120 seconds, total test/smoke execution <=10 minutes; at most 4 supplied-mesh reads and 4 selections of 128 cells. No GPU, CharLES, CFD or long-run execution.

Completed as planned. Budget clarification: up to four new requested 128-cell selections plus deterministic read/write validation replays; actual smoke used one mesh read and two new selections. All CPU execution stayed well below ten minutes.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Clarification-only update: user approved the selection contract recorded in the description and acceptance criteria. In particular, undersized bins fail rather than redistributing; balance refers to tracked counts, not underlying mesh-bin populations. Uniform-bin N < B is rejected. Routine seed/versioning/output-order/validation details were accepted. No further selection-policy decisions are blocking; implementation must still review current code and record its bounded test budget. No implementation, tests, source edits or solver execution performed in this clarification session; TASK-012 is unaffected.

Current user authorizes implementation, superseding historical clarification-only boundary. Prerequisite TASK-003 and TASK-031 handoffs reviewed; mapping v1 supports boundary definitions v1/v2 with dynamic bin count. Baseline: 151 relevant CPU tests passed in 1.11s. Fixed lifetime will use seed only (environment/episode excluded); episode lifetime requires explicit nonempty string environment_id/episode_id, hashed with seed and algorithm domain. Routine encoding/stream and saved-record rules will be documented.

Implemented and verified; full changed-path list, exact commands/results and successor contract: docs/tracking.md and docs/verification.md TASK-013. New tracking.py/tracking_workflow.py, tests/test_tracking{,_cli}.py, scripts/check_tracking.py, three examples/tracking-*.toml; updated config/cli/inspection, README/configuration/source plan/verification. No external/native/solver/smarties or existing artifact modifications.
Defaults uniform/count128/fixed/seed0; optional uniform_bin/episode; unsigned64 seed, explicit stable string environment/episode IDs. Algorithm channel-sgs-tracking-sha256-fisher-yates-v1 uses dedicated SHA-256 counter stream with rejection sampling and partial forward Fisher-Yates; exact derivation/stream consumption documented. Record v1 saves sorted global IDs/bins, mesh/boundary/mapping identities, policy, eligible/requested/achieved totals and per-bin counts plus seed/lifetime/episode inputs and derived key. Readers reproduce the draw, reject malformed/corrupt records including duplicate JSON keys, and can require expected policy/identity. IDs must be retained throughout collection by TASK-014; this task implements no live collector.
Final focused command: .venv/bin/python -B -m pytest -q -p no:cacheprovider tests/test_tracking.py tests/test_tracking_cli.py => 61 passed in 0.47s. Full CPU command: env -u CHANNEL_SGS_NATIVE_TEST -u CHANNEL_SGS_COLLECTION_BRIDGE_TEST -u CHANNEL_SGS_COLLECTOR_TEST -u CHANNEL_SGS_CHARLES_SOURCE CUDA_VISIBLE_DEVICES='' .venv/bin/python -B -m pytest -q -p no:cacheprovider => 702 passed, 166 opt-in skips in 11.01s. Native/collector executable and external writer-source checks intentionally disabled; no GPU/CharLES/CFD execution. pip check, git diff --check, new-file syntax/whitespace/symlink checks passed; settings-only episode example inspection exit0.
.venv/bin/python -B scripts/check_tracking.py => PASS, 133120 cells/29 bins; uniform and uniform-bin each 128 unique ascending IDs; uniform-bin 17 bins of4 and12 of5. One mesh read and two requested selections with temporary file round trips, removed on exit. Mesh sha256:31da0b67a6cb23e687a739619326be109ccf91f8b231cdff5ff2d0d368fd7e34; mapping sha256:a45ad2b05fc9a27212874fffe16dfafd1a26749f358c920b187d032660bfd15e. Selection identities: uniform sha256:6abd8eb3d8d2e06914dd257330c5e1f39e614f0cd47be2c700bb7405e7740b9a; uniform-bin sha256:330688c4637661f0b00dfcd70bb5bc572c25390b8cf472fddbad0b9e7d15bc28.
Implemented/small-test/supplied-mesh verified: all in-scope CPU work. Long-run verified:none; blocked in-scope:none. No new running-solver ID/gathering, storage-budget, physical validation or later milestone claim. No deferred expensive run applies to this one-shot CPU task; docs give runnable prerequisites/configs/create/validate commands, artifacts and failure checks; no resume needed. TASK-014 must retain global records, validate expected identity, resolve owned subsets and budget count with cadence/storage. Future expensive execution needs explicit approval. No follow-on task started.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented deterministic CPU global tracked-cell selection, strict TOML and explicit select/validate commands, versioned fully reproducible records, examples and aligned documentation. Defaults uniform/128/fixed/seed0; supports balanced bins with explicit capacity failures and stable episode-wise resampling. Verified 61 new tests, full CPU suite 702 passed/166 optional skips, and supplied-mesh 133120-cell/29-bin smoke with 128-ID uniform and balanced selections. Handoff and exact commands: docs/tracking.md and docs/verification.md TASK-013. No solver/GPU execution, live gathering or physical-validity claims.
<!-- SECTION:FINAL_SUMMARY:END -->
