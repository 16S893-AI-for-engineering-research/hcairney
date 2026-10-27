---
id: TASK-014
title: Implement tracked rows and bounded offline episode artifacts
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-27 23:11'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-011
  - TASK-012
  - TASK-013
  - TASK-008
references:
  - implementation_plan.md
type: task
ordinal: 14000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.4. Source: implementation_plan.md §§3, 6–7, 9, and §8 Stage 3.

Offline artifacts establish the transport/replay contract without live service complexity. Own aligned gathering, row/chunk/manifest schemas, integrity and bounded buffering. Exclude learner admission and socket transport. Inspect rollout/protocol reference patterns in §7 only.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Rows record episode/environment, global cell/bin ID, step/time, independent actor/critic observations and mapped action actually executed by the deployed snapshot; coordinate-only critics work.
- [ ] #2 Metadata includes schema/artifact identities, base/behavior/deployment provenance, noise settings, timing/cadence/selection, bin summaries, clipping/caps and chunk counts/hashes.
- [ ] #3 Chunked output stays pending until final completion; bounded allocations, complete chunk validation and conflicting retry rejection are exercised.
- [ ] #4 Small fixtures verify observation/action/sample alignment, all-cell statistics versus tracked rows and corruption/missing-chunk detection.
- [ ] #5 Episode artifacts retain the TASK-005 summary v1 source quantities and fixed scoring identities, plus selected mode/error; tracked rows never substitute for the full scored population. Derived labels must reconstruct from the validated source summary.
- [ ] #6 Rows pair preceding-endpoint preparation observations/actions with the next successfully completed collection step; preparation and completion timestamps are explicit, >=1 warmup step is enforced, and failed/final-unused preparations do not become accepted rows. Full-population scoring endpoint accounting is unchanged.
- [ ] #7 The single-rank writer rejects multiple ranks; versioned binary chunks plus JSON manifest use configurable chunk/CPU/GPU/episode limits, preflight size checks, bounded selected-row staging and synchronous writes. Resolved run settings and explicit environment/episode identities are retained.
- [ ] #8 All-owned-cell collection statistics separate lower/upper action clipping from viscosity caps, retain denominators and terminal totals, and log at a configurable interval in [1, collection_steps], including a final partial interval independently of row cadence.
- [ ] #9 Bounded verification reuses the TASK-011/012 four-episode/16-step case and preserved baseline, exercises multiple/partial chunks, and requires exact numerical unchanged-flow/restart equality and unchanged scoring bounds; unavailable idle-GPU checks are explicitly pending with reproducible continuation instructions.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Re-read prerequisite handoffs and current local/external solver code; record source identities and a bounded execution budget. Keep project implementation local and legacy smarties unchanged.
2. Serialize the agreed single-rank episode identity, row timing, artifact format, configurable resource limits and statistics contracts; update affected lifecycle documentation to distinguish preparation and completion endpoints.
3. Add selected-row batch gathering and staged acceptance around successful collection steps, preserving the solver's preparation/RK schedule and full-population return accumulation.
4. Implement bounded synchronous chunk writing, pending/final publication, strict independent artifact reading/validation and identical/conflicting retry rules. Preserve scoring sources, selection and deployment provenance.
5. Add deterministic CPU fixtures for all relevant observation pairings, alignment, cadence, limits, statistics, source-based label reconstruction and artifact failure cases; run declared bounded checks.
6. When an idle GPU is available, run bounded device checks and the unchanged TASK-011/012 four-episode/16-step case in fresh directories. Check new artifacts and exact unchanged-flow equality against preserved baseline evidence, without relaxing frozen scoring bounds.
7. Record exact commands/results, changed paths and resolved settings. If resources are unavailable, provide executable pending-validation instructions and distinguish implemented/CPU-verified/device-verified/solver-verified/blocked work; do not claim later milestone or physical-validity gates passed.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TASK-005 scoring handoff: episode bin summaries must retain summary v1 observed/reference volume-weighted velocity sums, volumes/counts, calculation version and fixed mesh/population/reference/floor/unit/mapping/boundary identities (docs/returns.md). Do not retain obsolete individual-cell error sums as sufficient statistics. Bin-profile means precede normalization/error; default global_volume/absolute. Serialize selected mode/error and objective identity; preserve separate lower/centreline/upper bins and count centreline once. This updates requirements only; no artifact implementation performed.

Agreed design and validation handoff (user-approved discussion; requirements only, no implementation or new tests):

Purpose and scope
- Package a completed frozen-policy solver episode as trustworthy offline training data: selected rows, full-population terminal scoring sources, provenance, bounded binary chunks and a JSON manifest. Reuse TASK-008/011/012/013 contracts. Learner admission, sockets, full-field storage, interrupted-episode resume and multi-rank assembly remain outside TASK-014.
- Implement single-rank assembly only and explicitly reject multiple ranks for this row-writing path. Preserve original global cell IDs so future multi-rank support does not redefine row identity.

Row timing and solver inspection
- Require at least one completed warmup step. This excludes stale preceding-policy preparations from collection, but does not erase the physical flow history of preceding policies.
- Capture paired float32 actor observations, independent critic observations (including eta-only), and the clipped direct C_S^2 action during the successful preparation at the preceding endpoint, for the next collection step. Stage the pair and accept it only after its associated collection step completes successfully. A failed step must not produce an accepted row. Do not record the final preparation for a nonexistent next collection step.
- Example: the last warmup endpoint supplies the pair for collection step 1. Record collection steps 1, 1+row_interval_steps, etc. Save preparation step/time separately from associated collection index and completion step/time.
- This intentionally supersedes the current post-step row-observation convention in docs/episodes.md and implementation_plan.md; update those contracts/tests during implementation. Full-population velocity accumulation remains at completed collection endpoints, with unchanged TASK-012 accounting.
- Source inspection of the current external cti_solver_ig_gpu.cu found no actor reevaluation during normal LOCAL_ACTOR RK stages. advanceSolutionGpu (approximately lines 5889-6008) uses calcRhsAndUpdateConsPrimDataGpu between stages, which does not call the actor; end-of-step calcSgsRhsAndUpdateConsPrimDataGpuRLSmag calls applyLocalActorDevice and prepares the next step. Setup/state-restoration calls also exist. Recheck actual source/hashes before changing hooks; this inspection is not a new solver run.
- native/adapter/adapter.cpp reuses inference buffers between batches. Gather selected rows while each batch is available, before reuse, rather than reading the last batch after full preparation. Never recompute a different observation/action for storage.

Format, buffering and limits
- Use versioned fixed binary row chunks plus a JSON manifest. Specify field widths, byte order, dimensions, ordering, chunk numbering and canonical hash rules; episode-level identities may be inherited by rows without duplication.
- Initial defaults: chunk_rows=4096, chunk_bytes=1 MiB payload, episode_bytes=256 MiB including a bounded metadata allowance. These are starting resource budgets, not scientific validation of data volume.
- Make chunk_rows, chunk_bytes, host_buffer_bytes, gpu_staging_bytes, episode_bytes and statistics_interval_steps configurable and serialize resolved settings. Choose compatible explicit host/GPU byte defaults from actual row sizes during implementation; these exact defaults remain an implementation detail to record.
- Use one CPU chunk buffer and bounded selected-cell GPU staging, not whole-episode GPU/CPU storage. Unconfirmed rows may wait on CPU until their associated step succeeds. Flush at whichever chunk threshold is reached first; stream accepted rows into chunks within the declared bounds.
- Synchronous writing: wait for each chunk write to finish and check success before reusing its buffer/continuing. No background writer or configurable buffer-count/asynchronous mode in this task.
- Before flow advancement calculate opportunities=ceil(collection_steps/row_interval_steps), rows=tracked_count*opportunities, actual row bytes and bounded metadata overhead. Reject incompatible budgets/counts/dimensions before allocation/advancement; ensure the selected-cell staging fits. Bound reader allocations/file sizes too. Larger budgets require explicit configuration. Write/limit failure poisons the episode and stops further advancement; never drop rows silently.

Completion and integrity
- One directory per episode. Write chunks via temporary files, flush completed files, and publish final names; publish a final manifest only after all expected chunks and the terminal summary validate. Renaming alone is not a machine-crash durability guarantee; readers must validate content even when a completion marker exists.
- Keep incomplete output pending and unavailable as completed training data. Accept byte-identical retries for the same chunk identity; reject conflicting contents, missing/corrupt chunks and inconsistent counts/identities. Never overwrite completed episodes.
- Preserve interrupted output for inspection, with a clear failure reason where possible; no interrupted-episode resume. A fresh attempt uses a fresh episode identity.

Statistics
- Separate lower/upper action-bound clipping from viscosity-cap activity. Measure all physical owned cells (no halos), at each collection step's starting preparation, independent of whether rows are due; exclude warmup. Not every RK evaluation or merely the tracked population.
- Count clipping when raw action is strictly outside its bounds and cap activity when uncapped viscosity exceeds its cap; equality alone is not clipping. Retain counts and explicit denominators, interval totals for logs, and whole-collection totals in the manifest.
- Require 1 <= statistics_interval_steps <= collection_steps; default to collection_steps. Log each interval plus any final partial interval. Do not equate logging cadence with measurement cadence.

Identity and configuration
- Extend the existing offline sequence with versioned artifact settings rather than introducing a separate scheduler. Require explicit environment_id and an explicit episode_id per policy/episode entry. Save the resolved configuration and hash.
- environment_id identifies one continuous solver trajectory, not hardware, rank, mesh, policy or physical settings. Consecutive episodes without flow reset retain it; independent trajectories and branches get new IDs. Future validated checkpoint continuation may retain it. Use (environment_id, episode_id) as episode identity; do not derive it from paths, time, rank or policy hash.
- Fixed tracking references one validated selection record reused across episodes; episode-wise tracking references the record matching the exact environment/episode identity. Retain a copy in the package; validate expected settings, mapping and selection identity before use.
- Inherit base actor, behavior/noise and deployment provenance from validated snapshot/export records, not manually duplicated sequence values. Preserve all TASK-005 summary v1 source quantities and fixed scoring identities, selected mode/error and objective identity. Reconstruct labels independently from the validated summary, never tracked rows.

Authorized bounded validation and unavailable-resource handoff
- Reuse the TASK-011/012 mesh, starting restart, policy sequence, fixed DT and four-episode/16-step case in fresh run/output directories, preserving earlier evidence. Use small chunk thresholds to exercise multiple chunks and a partial final chunk without adding solver steps. CPU fixtures cover corruption, missing chunks, conflicting retries and failure handling.
- Independently verify row timing/action alignment, selection, policy provenance, chunk completeness and reconstructed labels. Retain TASK-012's frozen scoring bounds unchanged.
- Require exact finite numerical equality against the existing TASK-011/012 baseline for matching retained flow/source arrays and final restart fields, including wall/control state. File bytes may differ for paths/metadata; numerical fields must not. If flow equality fails, stop and investigate/ask, never relax the check.
- User authorizes an idle/free GPU for the documented bounded checks only. Do not share an occupied GPU, stop other jobs, or assume earlier shared-GPU permission persists. Declare concrete CPU/build/GPU/CFD/output budgets before execution; no long-run authorization is implied.
- If no GPU is free, complete available implementation/CPU work and record progress, exact pending GPU/solver commands, configuration, prerequisites, resource/output limits, expected artifacts and success/failure checks so a fresh session can continue. Mark unavailable checks blocked/pending, never passed. This task update does not assert implementation, test success or physical validity.
<!-- SECTION:NOTES:END -->
