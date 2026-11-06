---
id: TASK-065
title: Add the single-node CMA launcher and train-resume CLI
status: To Do
assignee: []
created_date: '2026-11-06 08:46'
labels:
  - cma
dependencies:
  - TASK-062
  - TASK-063
  - TASK-064
references:
  - src/channel_sgs/cli.py
  - src/channel_sgs/precursor.py
  - src/channel_sgs/live_run.py
  - src/channel_sgs/gpu_guard.py
documentation:
  - docs/implement_cma_training.md
  - docs/precursor.md
  - docs/task027-pressure-history-gap.md
type: feature
ordinal: 68000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Assemble the CMA components into usable fresh/resumed campaigns inside one shared single-node Slurm allocation. This task owns the thin launcher, CLI, and end-to-end assembly rather than a second worker-supervisor layer or changes to the RL launcher. Multiple independent environments on one GPU are explicitly in scope, as are multiple GPUs on one node. Keep placement/launch separate from training so future remote launch does not require redesigning CMA; actual multi-node launch/qualification is deferred. The approved guide is authoritative. Expected scope: 2–3 agent sessions using substitute solver processes, not real GPU runs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 cma-train CONFIG and cma-resume RUN CONFIG connect validated/resolved configuration, generation controller, records/checkpoints, exchange, and worker startup. Validation precedes launch, and the generation-zero/completed-generation publication barriers are honored.
- [ ] #2 One Python controller launches independent single-rank solver processes directly inside the shared allocation. Explicit worker ID -> node -> assigned GPU placement supports distinct devices and repeated device assignments without population rounding or silently launching one multi-rank simulation.
- [ ] #3 Each environment has a unique working directory, log, temporary paths, and connection identity. Scheduler device assignments are preserved; numerical device IDs are not assumed to be physical NVIDIA indices.
- [ ] #4 Configurable bind/advertised address and port are used for network-capable communication. Project/input/retained-output shared paths are supported without requiring controller access to node-local files; the generation loop contains no localhost, local GPU numbering, or local process-inspection assumptions. Unsupported remote placements fail clearly rather than launching locally.
- [ ] #5 Fresh and resumed workers start from configured ordinary mesh/flow restart pairs with a common restart or explicit per-worker overrides. Resume records a new segment, retains previous output, restores optimizer state, discards partial-generation scores, and applies initial warmup to each newly started environment.
- [ ] #6 Completion, interruption, child exit, connection loss, invalid results, and checkpoint failure invoke owned-process cleanup and preserve useful completed/partial evidence. Unrelated processes are never terminated; there are no automatic retries, replacement workers, or failure penalties.
- [ ] #7 The launcher introduces no idle-GPU checks, memory polling/reservations, resource monitors, watchdog wrappers, hardware auto-selection, MPS management, or performance-based scheduling. Existing RL launcher safeguards remain unchanged.
- [ ] #8 Substitute solver process tests cover complete fresh/resumed campaigns, multiple workers on distinct and shared assigned GPUs, uneven populations, process/directory isolation, startup and early-exit failures, cancellation, waiting-worker stop, and cleanup without real GPU use.
- [ ] #9 Retained campaign output includes resolved settings, worker logs, candidate snapshots/vectors, assignments, validated summaries/scores, generation statistics, checkpoints, and distinct mean/best-observed exports. Ordinary diagnostics stay optional; full-field dumps and per-candidate flow restarts are not mandatory.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 CLI/launcher end-to-end substitute-process tests and relevant existing CLI/launcher regressions pass with commands/results recorded.
- [ ] #2 User documentation includes fresh/resume commands, explicit shared-GPU placement examples, shared-filesystem assumptions, trusted-checkpoint warning, optimizer-only resume limits, and the boundary between supported single-node execution and deferred multi-node support.
- [ ] #3 No real solver execution or production experiment configuration is claimed as authorized by this implementation task.
<!-- DOD:END -->
