---
id: TASK-064
title: Integrate CMA evaluation into the native solver lifecycle
status: To Do
assignee: []
created_date: '2026-11-06 08:46'
labels:
  - cma
dependencies:
  - TASK-063
references:
  - native/include/channel_sgs/episode.hpp
  - native/include/channel_sgs/boundary.hpp
  - native/src/live.cpp
  - native/adapter/episodes.inc
  - native/adapter/collection.inc
  - charles/src/BFM_RL_HC_TEST/charles_ig.cu
documentation:
  - docs/implement_cma_training.md
  - docs/episodes.md
  - docs/device-returns.md
  - docs/dpg-snapshots.md
type: feature
ordinal: 67000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Connect the CMA worker exchange to the canonical CharLES lifecycle while preserving continuous flow and existing RL/precursor behavior. This is the main native/solver integration task: the Python protocol contract is supplied by its dependency, while this task owns the native endpoint, episode ownership, collection, and canonical solver wiring. The approved guide is authoritative. Expected scope: 2–3 agent sessions. Host/native fixtures and build checks belong here; actual solver qualification requires separate approval and is tracked separately.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The canonical solver supports a distinct CMA mode implementing the versioned registration/assignment/activation/summary/wait/stop/error exchange without entering the RL replay or learner-update sequence.
- [ ] #2 A complete validated candidate snapshot is installed and its exact identity acknowledged before flow advances. The candidate remains fixed throughout its warmup and collection window, using the existing inference and snapshot validation contracts.
- [ ] #3 Each newly started environment uses separately configured initial warmup for its first actual evaluation on both fresh launch and resume; this replaces rather than adds ordinary warmup. Environments initially idle still receive initial warmup when first assigned; later evaluations use ordinary warmup.
- [ ] #4 Policy changes preserve continuous flow and current solver installation ordering: collection statistics reset, but flow does not reset and no forced RHS/field refresh is introduced.
- [ ] #5 The all-cell collector excludes warmup and imported initial state, time-averages accepted post-step velocities using fixed DT, and returns the documented volume-weighted bin summary with exact identities, sample count, duration, and step/time endpoints. No critic, replay, tracked-cell training rows, or gradient-update dependency is introduced.
- [ ] #6 Workers with no assignment or exhausted queues wait without advancing flow; generation waiting is explicit, and campaign stop releases waiting workers without an extra step.
- [ ] #7 Native protocol violations, invalid snapshots, lost communication, and solver errors follow strict campaign failure semantics rather than retrying or substituting penalties. Available error context reaches the controller or retained worker logs.
- [ ] #8 Host/native fixtures exercise protocol compatibility, activation/installation ordering, first versus ordinary warmup, repeated candidates on continuous flow, collector resets, summary identities, and wait/stop behavior. Existing RL and precursor modes retain their documented contracts.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Relevant host/native fixtures and existing lifecycle/collector/protocol regression tests pass; commands and results are recorded.
- [ ] #2 Canonical build checks are performed where the supported toolchain is available, with any unavailable check clearly recorded for solver qualification; native mode/configuration documentation is updated.
- [ ] #3 No real solver runs are performed without separate explicit approval, and source-level test evidence is not represented as solver or scientific qualification.
<!-- DOD:END -->
