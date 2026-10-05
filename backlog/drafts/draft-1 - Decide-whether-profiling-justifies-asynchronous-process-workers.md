---
id: DRAFT-1
title: Decide whether profiling justifies asynchronous process workers
status: Draft
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - deferred
  - decision
milestone: m-9
dependencies:
  - TASK-39
references:
  - implementation_guide.md
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.9; 1.3 D20.

Concurrency adds snapshot and restart risks and is unnecessary for initial scientific correctness.

Open decisions / blockers: D20 all asynchronous policies and resource limits remain undecided; this draft does not authorize concurrency.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Profiling quantifies a throughput need relative to sequential collection before activation.
- [ ] #2 A reviewed design covers worker-owned solver/behavior, coordinator-only optimization/replay, snapshot publication, lag/backpressure, thread budgets and duplicate rejection.
- [ ] #3 In-flight cancellation/checkpoint/restart semantics and concurrent snapshot-isolation acceptance tests are specified before implementation is split into tasks.
<!-- AC:END -->
