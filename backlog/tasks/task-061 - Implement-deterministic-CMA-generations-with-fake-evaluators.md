---
id: TASK-061
title: Implement deterministic CMA generations with fake evaluators
status: To Do
assignee: []
created_date: '2026-11-06 08:45'
labels:
  - cma
dependencies:
  - TASK-060
documentation:
  - docs/implement_cma_training.md
type: feature
ordinal: 64000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Establish the optimizer and scheduling behavior independently of solver execution so concurrency cannot silently change which continuous flow a candidate inherits. This task owns generation state and fake-evaluator tests; storage, networking, and launch remain separate tasks. Use the optional cma package rather than a custom optimizer and preserve the approved design. Expected scope: 1–2 agent sessions. CMA remains separate from the RL learner, with no critic, replay, or gradient updates.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 One generation owner mutates CMA using ask()/tell(); ask() is called once for the full configured population, and tell() once only after every candidate has one valid result, using the original search vectors and matching errors in candidate order.
- [ ] #2 Each generation retains immutable float32 deployment snapshots separately from original search vectors and matches results to the exact assigned candidate and snapshot.
- [ ] #3 Seeded shuffling produces balanced, predetermined per-worker queues with recorded assignment/order. Arrival timing never changes assignments or enables work stealing.
- [ ] #4 Population size remains independent of placement, with correct behavior for uneven queues, more workers than candidates, and more candidates than workers; workers with no remaining assignments are explicitly idle.
- [ ] #5 An environment receives initial warmup on its first actual evaluation, including when initially idle, and ordinary warmup thereafter. Candidate weights remain fixed over each warmup and collection window.
- [ ] #6 Incomplete or invalid generations never reach tell(); duplicate submissions cannot cause another update, and evaluation failures stop the campaign rather than adding penalties, retries, or replacement workers.
- [ ] #7 The controller stops cleanly at the fixed generation budget and reports CMA convergence indications without automatic optimizer restarts. A publication boundary prevents the next ask() until completed-generation persistence succeeds; generation zero has an equivalent pre-ask boundary.
- [ ] #8 CPU tests using the real optional CMA package and fake evaluators cover a known objective, reproducible assignment, out-of-order results, immutable original vectors, exact ask/tell counts, idle workers, and publication failure gating.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused CPU tests pass with reproducible seeds and recorded commands/results; no solver or GPU runs are needed.
- [ ] #2 The generation/evaluator and persistence boundaries are documented so later transport and storage work does not move CMA mutation into worker handlers.
<!-- DOD:END -->
