---
id: TASK-54
title: Aggregate complete forced evaluations under one frozen behavior
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-8
dependencies:
  - TASK-53
  - TASK-30
  - TASK-46
references:
  - implementation_guide.md
ordinal: 54000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4; 6.6; 6.8.

The physical objective is error of the ensemble mean, with every realization required to converge.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 One immutable behavior function/noise draw covers all fixed training realizations, each reset from the same unforced C=kappa baseline; aggregation precedes any learner update.
- [ ] #2 Only S=M yields an accepted mean and terminal returns; any failure pauses training, preserves all attempts and blocks selection/replay with no successful-subset score.
- [ ] #3 Completion-order invariance and error-of-mean versus mean-error tests pass; individual errors/spread reveal cancellation and M=1,f=0 matches the unforced lifecycle.
<!-- AC:END -->
