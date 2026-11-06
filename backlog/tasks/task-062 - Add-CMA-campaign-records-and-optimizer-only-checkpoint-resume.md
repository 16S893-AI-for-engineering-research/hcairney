---
id: TASK-062
title: Add CMA campaign records and optimizer-only checkpoint resume
status: To Do
assignee: []
created_date: '2026-11-06 08:45'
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
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Checkpoint, compatibility, and interruption tests pass; commands and evidence are recorded, including the generation-zero recovery case.
- [ ] #2 Record/checkpoint versions and the optimizer-only resume limitations are documented, including why resumed runs do not reproduce uninterrupted flow histories.
<!-- DOD:END -->
