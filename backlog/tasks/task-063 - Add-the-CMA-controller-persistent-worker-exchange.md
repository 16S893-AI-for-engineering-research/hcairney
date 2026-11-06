---
id: TASK-063
title: Add the CMA controller persistent worker exchange
status: To Do
assignee: []
created_date: '2026-11-06 08:46'
labels:
  - cma
dependencies:
  - TASK-061
references:
  - src/channel_sgs/live.py
  - src/channel_sgs/returns.py
  - src/channel_sgs/training_reporting.py
documentation:
  - docs/implement_cma_training.md
  - docs/live-boundary.md
  - docs/returns.md
type: feature
ordinal: 66000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a separate controller-side CMA exchange so independent continuous-flow solvers can wait, receive fixed policies, and return trustworthy summaries without entering the RL replay/update protocol. This task owns the versioned exchange specification, Python endpoint, and fake-peer tests; the following native integration task owns the solver endpoint and lifecycle wiring. Existing framing and snapshot checks may be reused where their contracts fit. The approved guide is authoritative. Expected scope: 2–3 agent sessions; no real solver execution.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The versioned network exchange covers worker registration, assignment and complete snapshot delivery, activation acknowledgement, completed summary, explicit waiting, stop, and error. Every evaluation is bound to campaign, resumed segment, generation, candidate, worker, worker-episode, and deployed snapshot identities.
- [ ] #2 The controller validates registration and exact assignment/snapshot activation before admitting results, including actual step/time boundaries, accepted sample count, collection duration, and scoring contract. Incomplete/invalid snapshots and identity mismatches are rejected.
- [ ] #3 Fitness is independently checked from the validated all-cell bin summary using the existing mapping/reference and normalization floor: sum(V_b * abs((U_b-Uref_b)/max(abs(Uref_b),u_floor)))/sum(V_b). Warmup/imported initial state are excluded, and means follow fixed-DT post-step time averaging before volume-weighted bin reduction, not averaging instantaneous errors.
- [ ] #4 Each result is counted once: an identical duplicate has no additional effect; conflicting, stale, misassigned, nonfinite, or otherwise invalid results stop the campaign. Validated bin summaries are retained alongside positive fitness for storage.
- [ ] #5 Multiple connections are serviced while other workers explicitly wait for generation completion. Startup, evaluation, and boundary timeouts are separately configurable and do not mistake legitimate waiting for ongoing evaluation.
- [ ] #6 Lost communication, timeout, or explicit worker error stops the campaign without retry, replacement worker, or failure penalty. Stop can release idle/waiting workers without requiring another evaluation or flow step.
- [ ] #7 Connections use configurable network-capable addresses and do not depend on shared Python memory or controller reads of node-local files. Communication remains separate from launch and CMA mutation stays with the generation owner.
- [ ] #8 Fake-peer tests cover concurrent and out-of-order workers, activation/identity mismatch, identical/conflicting duplicates, malformed or invalid scores/summaries, disconnects, all timeout classes, waiting, and stop, without critic/replay/tracked-row dependencies.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Python protocol and score-validation tests pass with recorded commands/results; existing transport/scoring regression tests remain passing.
- [ ] #2 The message/version/state contract and fixtures are documented for the native implementation, including identity fields, waiting semantics, and failure handling.
<!-- DOD:END -->
