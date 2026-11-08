---
id: TASK-062
title: Add CMA campaign records and optimizer-only checkpoint resume
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-06 08:45'
updated_date: '2026-11-08 01:06'
labels:
  - cma
dependencies:
  - TASK-061
documentation:
  - docs/implement_cma_training.md
  - docs/task027-pressure-history-gap.md
type: feature
ordinal: 65000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Make interrupted campaigns recoverable without claiming to recover the original flow trajectory. Continuous-flow scores carry worker history, so partial evaluations must remain inspectable but must never leak into a new resumed attempt. This task owns CMA records, checkpoint publication, and resume compatibility, not RL checkpoint/replay recovery or exact worker-flow capture. The approved implementation guide is authoritative. Expected scope: 2–3 agent sessions; CPU-only validation.

## Agreed storage and scope clarifications

- Keep file count low: use a small, fixed set of append-only files per segment for evaluation records and packed candidate data, rather than files/directories per candidate, result, or generation. Retain every original search vector, immutable deployed snapshot, assignment, validated summary, and score, including partial-generation evidence. Total retained bytes will grow with evaluations; this is not a constant-size archive.
- Record generation preparation before evaluations and accepted results as they arrive. The existing completed-boundary publisher alone cannot preserve interrupted-generation evidence, so add a small recording interface alongside it. Production summary/scoring validation remains owned by TASK-063; storage retains validated output. Fitness is finite and nonnegative; zero is valid (the existing acceptance criterion wording "positive fitness" does not exclude zero).
- Keep only the current and previous valid full optimizer checkpoint bundles. Delete older bundles only after the new checkpoint and required policy exports are safely committed. Arbitrary historical-generation resume is not supported. Keep historical evaluation evidence even after its full optimizer checkpoint is removed. Avoid unnecessary repeated copies of unchanged best-policy exports where this preserves the committed bundle's integrity.
- Publish optimizer state, required exports, and record references as one coherent committed boundary, for example through an immutable bundle and an atomically replaced latest manifest. Recovery must tolerate an interrupted final append without invalidating earlier committed evidence; partial or uncommitted data cannot enter optimizer updates or restored best-policy state. Document handling of incomplete writes versus damaged committed checkpoints; do not silently skip a committed update.
- CMA must not trigger flowfield or solver-state saves at generation boundaries. Resume references existing ordinary mesh/flow restart inputs; do not copy those inputs into every checkpoint. Separately requested ordinary solver diagnostics remain optional. No new full-field output, replay recovery, or coordinated worker-flow capture is introduced.
- Multiple workers on one node, including workers sharing a GPU, are supported by records and resume. Retain separate worker identities, assignments, restart inputs, and placement metadata, with separate worker working directories/logs within each segment when assembled by TASK-065. There is one campaign optimizer, not one optimizer per worker. TASK-063 owns communication; TASK-065 owns process launching, GPU assignment, CLI commands, and assembly. Changing worker count or placement on resume does not change population or rebuild the distribution; every newly started environment receives initial warmup.
- Exact filenames and directory names below are illustrative, not an additional file-format contract. Keep components small and document the selected formats, compatibility rules, and recovery behavior before implementation.

## Illustrative run layout

run/
  campaign.json                     Original actor, contracts, format versions
  checkpoints/
    latest.json                     Pointer to committed checkpoint bundle
    checkpoint-000004/              Previous valid bundle
      state.pkl                     Full optimizer/RNG state and metadata
      mean.dpg
      best-observed.dpg              Only when an observed best exists
    checkpoint-000005/              Current committed bundle, same structure
  segments/
    segment-0001/
      segment.json                  Effective settings, placement, restart inputs
      records.jsonl                 Append-only assignments/results/statistics/failures
      candidates.bin                Packed original vectors and snapshot bytes
      workers/
        worker-0/                   Effective input, working files, solver log
        worker-1/
    segment-0002/                   New resume attempt; prior evidence untouched

Generation completion appends evidence and publishes one replacement checkpoint bundle; it does not create an accumulating set of per-generation record files or flowfield dumps. Temporary publication files may exist during writes. Keep current and previous bundles after successful cleanup. New segments add a fresh set of segment files; worker files grow with worker count.

## Storage sizing context (not an acceptance limit)

The example 5 -> 8 -> 8 -> 1 actor has 129 parameters. CPU-only measurements of the installed CMA optimizer with population 8 produced about 0.305 MiB after one generation and 0.307 MiB after 20 generations, or roughly 0.6 MiB for two retained optimizer states, excluding surrounding metadata/exports. Larger full-matrix optimizers scale approximately as 16 * parameter_count^2 bytes plus bookkeeping and population-dependent storage. Worker count does not multiply optimizer state. These estimates do not prescribe the production actor or population.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An initialized generation-zero checkpoint is published before the first ask(); subsequent checkpoints represent completed tell() updates and are published with required policy exports before the next ask(). Publication is atomic, preserves the previous valid checkpoint on failure, and failure stops further training.
- [ ] #2 Checkpoints retain full CMA adaptation/distribution state and counters; all candidate-generation and assignment RNG state; population; actor layout/contract; scoring identity; resolved settings; package/checkpoint compatibility versions; original actor identity; mean policy; best observed candidate/score; and links to completed-generation records.
- [ ] #3 Campaign records retain original search vectors, immutable deployed snapshots, predetermined assignments/order, validated bin summaries and positive fitness, generation statistics, input/policy/scoring identities, step/time endpoints, and campaign/segment/generation/candidate/worker/worker-episode identities. Mean and best-observed exports are distinct and are not labelled independently validated best policies.
- [ ] #4 Resume restores the last valid completed-generation state into a new segment without overwriting prior evidence. It reevaluates the entire next generation from restored pre-ask state, excluding old partial scores from optimizer updates and restored best-policy state.
- [ ] #5 Worker count, shared-GPU placement, node placement metadata, and common/per-worker ordinary restart inputs can change without altering population or rebuilding the CMA distribution. Segment records retain effective settings, placement, and restart inputs; new environments are marked for initial warmup.
- [ ] #6 Resume rejects incompatible actor layout, scoring contract, optimizer/checkpoint state, and population changes. Documented runtime changes such as restart paths, placement, initial warmup, timeouts, and budget extension are allowed; other scientific-setting changes are explicitly declared or rejected, never silently accepted as equivalent.
- [ ] #7 CPU interruption/fault tests before, during, and after update/publication show no skipped unapplied update or double application of a committed update, preserve the last valid checkpoint after failed writes, and demonstrate correct restoration of all RNG state and exclusion of partial results across segments.
- [ ] #8 Checkpoint loading is explicitly restricted/documented for trusted campaign files when executable serialization is used; no solver-state snapshots, replay restore, or coordinated worker-flow capture are required.
- [ ] #9 Campaign storage uses a bounded number of packed/append-only evidence files per segment, not per-candidate/result/generation files; generation preparation and accepted results are retained before completion. Interrupted trailing writes preserve earlier committed evidence and cannot contaminate resumed optimizer or best-policy state.
- [ ] #10 After successful publication and cleanup, only the current and previous valid full optimizer checkpoint bundles are retained. Older bundles are removed only after the new coherent checkpoint/export boundary commits; historical evaluation evidence remains available. Arbitrary historical-generation resume is not promised.
- [ ] #11 CMA triggers no generation-boundary flowfield or solver-state saves and does not copy ordinary restart inputs into each checkpoint. Separately requested ordinary solver diagnostics remain optional.
- [ ] #12 CPU fault tests cover interrupted evidence appends and checkpoint retention/cleanup ordering as well as coherent state/export publication; documentation describes the compact layout, retained-evidence growth, two-checkpoint recovery window, and multiple-workers-per-node/shared-GPU storage support.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Checkpoint, compatibility, and interruption tests pass; commands and evidence are recorded, including the generation-zero recovery case.
- [ ] #2 Record/checkpoint versions and the optimizer-only resume limitations are documented, including why resumed runs do not reproduce uninterrupted flow histories.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Document compact versioned records, atomic bundle publication, compatibility checks, and trusted optimizer-only recovery before implementation.
2. Add preparation/result recording hooks and a restored-boundary controller path; implement packed evidence, coherent checkpoints/exports, and two-bundle retention.
3. Add CPU tests for generation zero, RNG recovery, partial evidence exclusion, configuration compatibility, torn appends, and publication/cleanup failures. Run red/green and regression checks only inside debug-gpu Slurm allocations.
4. Record job IDs, commands, results and evidence; verify acceptance criteria and document limitations.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User clarification: run TASK-062 tests inside a Slurm allocation on this cluster’s debug-gpu partition (the documented partition spelling, referred to conversationally as debug_gpu), not on the login node. Follow README.md, "CPU tests on the Slurm cluster", for the host compiler/header environment, single-threaded numerical libraries, hidden CUDA devices, short node-local TMPDIR, and temporary-file retention settings. Keep native GPU/solver execution opt-ins disabled: TASK-062 remains CPU-only validation even though the allocation is on debug-gpu. Record the Slurm job ID, test commands, results, and retained evidence paths; docs/cma-controller.md provides the preceding TASK-061 debug-gpu test example. This note does not authorize real solver or GPU execution.

Implemented version-1 compact evidence and coherent checkpoint/export bundles in src/channel_sgs/cma_storage.py, plus controller prepare/accept recording hooks and restored-boundary initialization. Documented formats, compatibility and recovery before implementation in docs/cma-storage.md.
CPU red/baseline job 6191142 (debug-gpu, d-7-5-2): expected missing storage API failure, 29 existing controller tests passed. Green job 6191159: 64 passed. Expanded focused regression job 6191165: 239 passed in 57.75 s (CMA storage/controller/actor/config/integration, snapshots, returns). Logs and JUnit files: runs/task062-cpu-tests/slurm-<job>.out and results-<job>.xml. Full CPU suite job 6191167 is in progress. All jobs use scripts/test-task062-cpu.sh with README compiler/headers, hidden CUDA, disabled device/solver opt-ins and short /tmp storage.
<!-- SECTION:NOTES:END -->
