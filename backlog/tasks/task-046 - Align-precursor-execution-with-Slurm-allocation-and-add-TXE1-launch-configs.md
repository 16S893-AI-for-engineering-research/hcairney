---
id: TASK-046
title: Align precursor execution with Slurm allocation and add TXE1 launch configs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-03 19:50'
updated_date: '2026-11-03 19:50'
labels: []
dependencies: []
ordinal: 49000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Precursor execution still accepts workstation GPU indices inside Slurm and existing level2 DSM precursor settings contain workstation paths. User approved shared allocation checks, a precursor wrapper, and a new minimally changed TXE1 config copy. Only CPU-only tests (debug-gpu, no GPU, 1 node/task, 4 CPUs, 16 GiB, 15 minutes) and a separate GPU preflight (one Volta, at most five minutes) are approved; no CFD, integration run, or prepared-run consumption. Copied level2 mapping/reference artifacts were validated by the user. Production partition/time remain unselected and must be explicit at submission.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Precursor uses the shared single-GPU Slurm UUID policy, rejecting manual selections and invalid allocations while preserving workstation behavior and existing capability/memory/idle guards.
- [ ] #2 Precursor Slurm wrapper validates allocation before consuming a prepared root, runs only precursor-run, records resource/allocation evidence, and cleans up owned processes and scratch without automatic retry.
- [ ] #3 Fresh TXE1 config directory changes only run identity/output, cluster MPI/solver and human-input paths, and removes manual GPU selection; scientific settings and original directory stay unchanged.
- [ ] #4 CPU-only regressions and approved allocated GPU preflight pass with retained evidence; no solver launch or prepared-root consumption occurs during task validation.
- [ ] #5 Documentation explains preparation/submission, explicit production resource selection, one-shot semantics, and verification limits.
<!-- AC:END -->
