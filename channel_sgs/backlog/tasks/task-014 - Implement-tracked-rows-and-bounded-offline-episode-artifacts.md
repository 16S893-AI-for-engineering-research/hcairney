---
id: TASK-014
title: Implement tracked rows and bounded offline episode artifacts
status: Done
assignee:
  - '@openai'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-28 00:37'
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
- [x] #1 Rows record episode/environment, global cell/bin ID, step/time, independent actor/critic observations and mapped action actually executed by the deployed snapshot; coordinate-only critics work.
- [x] #2 Metadata includes schema/artifact identities, base/behavior/deployment provenance, noise settings, timing/cadence/selection, bin summaries, clipping/caps and chunk counts/hashes.
- [x] #3 Chunked output stays pending until final completion; bounded allocations, complete chunk validation and conflicting retry rejection are exercised.
- [x] #4 Small fixtures verify observation/action/sample alignment, all-cell statistics versus tracked rows and corruption/missing-chunk detection.
- [x] #5 Episode artifacts retain the TASK-005 summary v1 source quantities and fixed scoring identities, plus selected mode/error; tracked rows never substitute for the full scored population. Derived labels must reconstruct from the validated source summary.
- [x] #6 Rows pair preceding-endpoint preparation observations/actions with the next successfully completed collection step; preparation and completion timestamps are explicit, >=1 warmup step is enforced, and failed/final-unused preparations do not become accepted rows. Full-population scoring endpoint accounting is unchanged.
- [x] #7 The single-rank writer rejects multiple ranks; versioned binary chunks plus JSON manifest use configurable chunk/CPU/GPU/episode limits, preflight size checks, bounded selected-row staging and synchronous writes. Resolved run settings and explicit environment/episode identities are retained.
- [x] #8 All-owned-cell collection statistics separate lower/upper action clipping from viscosity caps, retain denominators and terminal totals, and log at a configurable interval in [1, collection_steps], including a final partial interval independently of row cadence.
- [x] #9 Bounded verification reuses the TASK-011/012 four-episode/16-step case and preserved baseline, exercises multiple/partial chunks, and requires exact numerical unchanged-flow/restart equality and unchanged scoring bounds; unavailable idle-GPU checks are explicitly pending with reproducible continuation instructions.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Pin current source/baseline identities; retain the approved scope and declared budgets.
2. Test-first implement versioned binary rows, bounded synchronous pending/final writer and independent Python validation with source-summary label reconstruction.
3. Extend the offline sequence with explicit identities, selection and versioned limits; preflight before advancement. Gather selected paired observations/executed actions from each existing inference batch, stage preceding-endpoint data, accept only on successful completion; accumulate independent all-owned statistics.
4. Integrate opt-in hooks without changing flow/RK/scoring and update timing/settings documentation.
5. Run deterministic CPU/device/regression tests and fresh four-episode/16-step solver check only on idle GPU; independently compare artifacts, exact baseline flow/restart and unchanged frozen score bounds.
6. Record changed paths, exact commands/results and reproducible continuation instructions; stop and ask on unresolved design or flow/scoring contradictions.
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

Current-source audit: end-of-step LOCAL_ACTOR still prepares the next step; normal intermediate RK calls do not reevaluate the actor. The adapter reuses 4096-cell batches, so gathering must occur before reuse. GPUs 2/3/4 currently have zero memory use and no compute processes (availability must be rechecked before execution). No unresolved requirement found so far. Declared budgets: CPU commands <=300s each, <=10min total, one numerical thread, <=2GiB RSS; native/solver builds <=2 jobs, <=1800s each, <=16GiB host and <=5GiB new files. Device checks only on an idle GPU, <=256MiB explicit fixture buffers, <=300s each, <=10min total. CFD at most the authorized four episodes/16 steps per fresh attempt, <=300s per attempt/1200s total, one rank/idle GPU, <=1GiB total outputs; no long runs. Preserve TASK011/012 evidence, inputs and frozen scoring bounds.

Implementation and bounded verification complete; this supersedes the historical requirements-only notes. All implementation remains local under channel_sgs. Selected external cti_solver_ig_gpu.cu and Makefile are byte-unchanged (evidence/task014/external-source-preserved.json); only the selected executable was rebuilt using existing hook/include wiring. Legacy smarties and reference projects unchanged.

Resolved contracts/settings: artifact version1, little-endian 36-byte chunk header and rows of52+4*(actor_dim+critic_dim+1) bytes. Explicit environment/episode pair inherited from manifest; policies retain validated TASK013 selection records and actual TASK008 deployment metadata/provenance. Capture existing inference-batch features/clipped direct C_S^2 before reuse, retain bounded selected GPU staging and one CPU pending set, accept only after successful associated collection completion; >=1 warmup, failed/final-unused preparations excluded. TASK012 scoring endpoint accounting unchanged. One synchronous CPU chunk buffer; temporary/fsync/no-overwrite final files, identical retry accepted/conflicting retry rejected, revalidate all chunks before final manifest. No interrupted resume; new identity/directory for another attempt.
Defaults: chunk_rows4096, chunk_bytes1MiB, host_buffer4MiB, gpu_staging1MiB, episode256MiB, statistics interval=collection_steps. Fixed metadata allowance1MiB, <=512 chunk descriptors and bounded terminal summary; incompatible resource/metadata limits rejected before row allocation/advancement. Reader has independent default ceilings and requires the independently expected scoring contract. Source summary v1 and objective identity retained; labels reconstruct from full-population sources, never tracked rows. All-owned starting-preparation statistics separately count strict raw lower/upper clipping and uncapped viscosity>cap, including denominators, interval logs/final partial interval and terminal totals.

Final evidence: full CPU724 passed/187 opt-in-source skips19.02s (cpu-final-4.log); five optional external host serializer tests separately passed0.68s (host-writer.log). All182 actual native/device tests passed68.23s (device-final-3.log), including21 new tests across all10 observation pairings, fixed/episode tracking, uniform/uniform-bin selections, failure rejection and strict clipping/cap equality. Native/adapter sandbox build/read passed without /home,/mnt/network/GPU. Final native build8.84s; solver build42.49s. pip check, final syntax/whitespace and git diff --check passed.
Two fresh approved four-actor/16-step cases ran: v1 exit0/26.33s and final v2 exit0/25.90s, total32 new CFD steps/52.23s (<1200s), combined747911282 run bytes (<1GiB). v2 reran after metadata preflight tightening; no bounds, DT, warmup, policies, scoring or flow calculations changed. Initial GPU2 preflight correctly blocked new unrelated jobs; GPU3 was then confirmed idle for solver/final device work. No sharing or stopped jobs. Current v2: four excluded warmups,12 scored intervals,1024 rows/20 chunks, per-episode chunks53/53/53/53/44, 128 tracked vs133120 scored cells,399360 all-owned statistical denominator per episode. All row actions exactly match the deployed snapshot evaluated from stored f32 features; all source features match preceding endpoints within unchanged TASK009 bounds.
Exact finite numerical unchanged-flow equality passed16 source snapshots,16 native snapshots and37 final restart fields including wall/control state; all4 episodes/all6 scoring choices pass unchanged TASK012 a-priori-bounds-final.json. Evidence: comparison-v2.json and artifacts-v2-verified.json. Postflight preserved19 current input hashes,28 native/build identities and all186 TASK011+181 TASK012 historical artifact hashes. Final27 changed project source/test/doc identities recorded in implementation-sha256.json. Both new run directories and all earlier evidence remain preserved; never relaunch/overwrite them.

Complete changed paths, exact commands, budgets, resolved schemas/settings, expected artifacts/failure checks and reproducible continuation: docs/episode-artifacts.md and docs/episode-artifacts-validation.md; overview in docs/verification.md TASK014. Implemented/CPU-verified/device-verified/bounded single-rank solver-verified. No remaining blocked in-scope GPU checks. NOT long-run, multi-rank row, physical/performance, learner-admission/replay/socket or interrupted-recovery verified. No validated long config/resume exists; any specific expensive follow-up requires explicit approval. TASK015 and all follow-on tasks remain unstarted; no later milestone gate claimed passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented single-rank bounded offline episode packages: preceding-endpoint paired rows, independent critic observations, full-population source summaries, deployment/selection provenance, strict all-owned statistics and synchronous pending/final binary+JSON publication with independent validation. Verified724 CPU tests,5 host serializer tests,182 actual device/native tests and fresh four-actor/16-step solver cases. Final case has1024 rows/20 chunks; exact16 source/16 native snapshots and37 restart fields match preserved baseline; all6 scoring choices pass unchanged bounds. Preserved367 historical artifacts and original inputs; no external source changes. Contracts/commands/evidence: docs/episode-artifacts{,-validation}.md. Long-run, physical, multi-rank rows, learner/live/recovery gates remain outside this completed task.
<!-- SECTION:FINAL_SUMMARY:END -->
