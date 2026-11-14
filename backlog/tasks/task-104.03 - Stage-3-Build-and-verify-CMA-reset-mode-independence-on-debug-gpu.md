---
id: TASK-104.03
title: 'Stage 3: Build and verify CMA reset-mode independence on debug-gpu'
status: To Do
assignee: []
created_date: '2026-11-14 01:29'
labels: []
dependencies:
  - TASK-104.02
references:
  - docs/build-charles.md
  - docs/task074-stage3.md
  - docs/task066-qualification.md
  - docs/task027-pressure-history-gap.md
parent_task_id: TASK-104
type: task
ordinal: 103000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Build the completed reset-mode feature and run one separately approved short solver verification scenario. The agreed numerical check is A then B then A, not exact fresh-launch equivalence. Combine candidate independence, within/across-generation reset boundaries, and existing diagnostic output checks in that bounded scenario. Resume and continuous-mode control paths are covered by Stage 2 automated tests; no separate fresh-launch, resume, or continuous-mode CFD runs are in scope unless new evidence prompts user review. Builds and all verification tests must use documented default_group/debug-gpu allocations and the pinned project environment. Task creation is not approval to submit solver jobs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Before solver execution, a written verification proposal receives explicit user approval covering candidate/restart inputs, sequence and generation placement, warmup/collection steps, total steps, launches, CPUs/RAM/GPUs, walltime, comparison fields, tolerances, and stop/retry rules.
- [ ] #2 The verification build follows docs/build-charles.md in debug-gpu allocations; source revision, build commands/logs, executable identity, and environment are retained. Successful compilation alone does not authorize solver execution.
- [ ] #3 One approved short reset-mode scenario runs A, B, A through the real assignment/reset path with distinct evaluation identities and a sequence placement exercising resets both within and across generations.
- [ ] #4 The two A rollouts have matching restored initial state and agree on preselected solver fields and rollout measurements at equal steps since reset under preapproved tolerances; absolute clock labels are not treated as physical differences, and scores alone are insufficient evidence.
- [ ] #5 Verification demonstrates increasing absolute step/time, full warmup each rollout, preserved directory structure, unique preserved WRITE_IMAGE output, coherent WRITE_FORCE output, and CONDITIONAL_PROBE statistics without prior-candidate samples.
- [ ] #6 All verification testing, including CPU-only checks, runs on default_group/debug-gpu with suitable explicit GPU requests only where needed; job IDs, commands, resources, accounting, outputs, and comparison results are retained.
- [ ] #7 No dedicated fresh-launch, campaign-resume, or continuous-mode solver run is added, and no tolerance relaxation, budget extension, automatic rerun, or unapproved extra scenario occurs; failures or new shared-numerics concerns stop for review.
- [ ] #8 Final evidence states what independence and diagnostic checks establish, documents limitations and any approved pressure-history changes, and references Stage 2 automated resume/continuous-mode evidence without claiming numerical identity for continuous mode.
<!-- AC:END -->
