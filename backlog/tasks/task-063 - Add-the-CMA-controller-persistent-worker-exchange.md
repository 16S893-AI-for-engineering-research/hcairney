---
id: TASK-063
title: Add the CMA controller persistent worker exchange
status: Done
assignee:
  - '@codex'
created_date: '2026-11-06 08:46'
updated_date: '2026-11-08 04:12'
labels:
  - cma
dependencies:
  - TASK-061
references:
  - src/channel_sgs/live.py
  - src/channel_sgs/returns.py
  - src/channel_sgs/training_reporting.py
  - src/channel_sgs/cma_controller.py
  - src/channel_sgs/cma_storage.py
documentation:
  - docs/implement_cma_training.md
  - docs/live-boundary.md
  - docs/returns.md
  - docs/cma-exchange.md
type: feature
ordinal: 66000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a separate controller-side CMA exchange so independent continuous-flow solvers can wait, receive fixed policies, and return trustworthy summaries without entering the RL replay/update protocol. This task owns the versioned exchange specification, Python endpoint, and fake-peer tests; the following native integration task owns the solver endpoint and lifecycle wiring. Existing framing and snapshot checks may be reused where their contracts fit. The approved guide is authoritative. Expected scope: 2–3 agent sessions; no real solver execution.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The versioned network exchange covers worker registration, assignment and complete snapshot delivery, activation acknowledgement, completed summary, explicit waiting, stop, and error. Every evaluation is bound to campaign, resumed segment, generation, candidate, worker, worker-episode, and deployed snapshot identities.
- [x] #2 The controller validates registration and exact assignment/snapshot activation before admitting results, including actual step/time boundaries, accepted sample count, collection duration, and scoring contract. Incomplete/invalid snapshots and identity mismatches are rejected.
- [x] #3 Fitness is independently checked from the validated all-cell bin summary using the existing mapping/reference and normalization floor: sum(V_b * abs((U_b-Uref_b)/max(abs(Uref_b),u_floor)))/sum(V_b). Warmup/imported initial state are excluded, and means follow fixed-DT post-step time averaging before volume-weighted bin reduction, not averaging instantaneous errors.
- [x] #4 Each result is counted once: an identical duplicate has no additional effect; conflicting, stale, misassigned, nonfinite, or otherwise invalid results stop the campaign. Validated bin summaries are retained alongside positive fitness for storage.
- [x] #5 Multiple connections are serviced while other workers explicitly wait for generation completion. Startup, evaluation, and boundary timeouts are separately configurable and do not mistake legitimate waiting for ongoing evaluation.
- [x] #6 Lost communication, timeout, or explicit worker error stops the campaign without retry, replacement worker, or failure penalty. Stop can release idle/waiting workers without requiring another evaluation or flow step.
- [x] #7 Connections use configurable network-capable addresses and do not depend on shared Python memory or controller reads of node-local files. Communication remains separate from launch and CMA mutation stays with the generation owner.
- [x] #8 Fake-peer tests cover concurrent and out-of-order workers, activation/identity mismatch, identical/conflicting duplicates, malformed or invalid scores/summaries, disconnects, all timeout classes, waiting, and stop, without critic/replay/tracked-row dependencies.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Python protocol and score-validation tests pass with recorded commands/results; existing transport/scoring regression tests remain passing.
- [x] #2 The message/version/state contract and fixtures are documented for the native implementation, including identity fields, waiting semantics, and failure handling.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Write the precise CMA wire/message/state contract and fake/native-facing fixtures using the agreed design; identify and document native timing assumptions for TASK-064.
2. Add bounded network-capable framing/session handling, per-worker connection service, and owner-thread request routing without changing existing RL contracts.
3. Add registration/activation tracking and the production summary validator; integrate existing assignment, receipt, recording, and failure hooks.
4. Implement explicit pushed waiting, separately configurable deadlines, strict campaign failure, and bounded stop delivery, including owner/publication-busy cases.
5. Add deterministic TCP fake-peer tests for normal/uneven/concurrent scheduling, identities/activation, score and timing validation, duplicate handling across generation boundaries, errors/disconnects, all timeout classes, waiting, and stop.
6. Run focused Python protocol/scoring tests and existing transport/scoring regressions; record commands/results and finalize protocol documentation for TASK-064. No real solver runs.

Implementation approach: keep the agreed six-step plan; specify a separate bounded TCP protocol and binary64 repeated-addition timing bound, then build score/session checks test-first and a connection-thread/owner-thread server. Reuse controller/storage hooks and snapshot/JSON codecs without importing RL state. Exercise CPU TCP peers and existing regressions only.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Agreed design from user discussion

- Scope: Python protocol endpoint, production result validation, protocol documentation, and fake-worker tests only. TASK-064 owns the C++/CharLES endpoint, real collection, boundary waiting, and normal early shutdown; TASK-065 owns launcher/startup wiring and generated effective solver inputs. No implementation or solver runs were authorized by this task-record update.
- Registration is the first worker message after connection. Solver CMA startup code (TASK-064), configured by the launcher (TASK-065), supplies worker/campaign/segment identity, restart step/time, deployment and scoring identities, protocol version, and fixed DT. Validate against independently expected settings; reject unexpected workers, duplicate connections, and old segments.
- Send assignment metadata and complete existing-format snapshot bytes together. Proposed sequence: register -> assignment/wait/stop; assignment -> activated -> activation accepted; only then run warmup and collection; result -> result accepted -> next assignment/wait/stop. Exact schemas and sequencing must be specified before coding.
- Use controller-pushed assignments and stop on persistent connections, not worker polling. After explicit Wait, the solver main thread blocks on network input without advancing flow or busy-looping. Assignment resumes work; Stop enters normal shutdown without another flow step. No heartbeat extension initially; socket-loss detection and applicable deadlines remain required.
- Use one Python connection-service thread per configured worker and one controller-owning thread. Forward requests through bounded queues; only the owner invokes CMAController and mutates CMA. Requests may queue while the owner is busy. Connection servicing must remain responsive to disconnection/shutdown while awaiting owner responses or checkpoint publication. A detected failure must prevent later assignments from being released, including during publication.
- Startup timeout: service readiness until all expected workers finish registration. Boundary timeout: bounded registration, assignment/snapshot delivery, activation exchange, result transfer/acknowledgement, and stop delivery operations. Evaluation timeout: activation acceptance until a complete result arrives, covering warmup plus collection. Use monotonic whole-operation deadlines, not deadlines extended indefinitely by byte progress. Explicit generation/publication waiting is not active evaluation and has no evaluation timeout. Stop delivery is best-effort within a bound, never an indefinite shutdown wait.
- Evaluation timeout is configurable wall-clock time and must allow the longest expected warmup/collection plus margin, including initial warmup and GPU sharing. Initially one sufficiently generous configured limit is adequate. Timeout fails the campaign; it never shortens collection or creates a partial score.
- Results carry the existing compact all-cell bin summary, not merely a worker-computed fitness scalar. Supply a production validate_summary callback using independently expected scoring settings and episode_error, plus activation and timing checks; reuse controller duplicate handling and storage hooks. Fitness is computed independently and retained with the validated summary.
- Track worker positions from registration. Activation must match the restart position or previous evaluation endpoint. Require exact step/sample counts: collection start = activation step + assigned warmup; collection end = collection start + assigned collection steps; accepted samples = assigned collection steps; duration = collection steps * fixed DT. Exclude warmup/imported state and reject reported advancement while waiting. Define finite-time comparison tolerances accounting for repeated fixed-DT addition, with native-arithmetic assumptions documented and fixtures prepared for TASK-064; do not silently invent an unqualified universal tolerance.
- Accepted sample count is evidence of completed collection and catches off-by-one/incomplete-window errors; endpoints, duration, and count are checked together. TASK-064 must produce these fields from actual collector/lifecycle state. Consistent reports do not prove producer arithmetic or actual flow behavior; native tests and separately approved TASK-066 runs supply that evidence.
- Uneven queues intentionally permit different worker step/time endpoints. NSTEPS is a safe overall bound, not the evaluation scheduler. Exhausted workers wait without extra steps and stop normally on the controller message even below NSTEPS. Generated input budgeting belongs to TASK-065; solver early-stop handling belongs to TASK-064.
- Add a separate CMA protocol module/identifier/version with configurable network-capable bind/advertised addresses. Reuse snapshot codecs, strict JSON/canonicalization, scoring helpers, and framing primitives only where compatible. Do not relax existing RL restrictions globally or inherit replay/reconnect behavior. Specify bounded control/summary/snapshot sizes, buffered data, pending requests, one connection per worker, and one active evaluation per worker.
- Fake workers are Python TCP test clients, not production supervisors. They register, decode snapshots, acknowledge activation, simulate step/time bookkeeping, return synthetic bin summaries with known fitness, and obey wait/stop. Use controllable threads/signals for concurrent and out-of-order scenarios rather than arbitrary sleeps. Inject bad identities/snapshots/counts/times/summaries, duplicates, disconnects, worker errors, and all timeout classes without solver/GPU execution.

Before implementation, finish exact field schemas, version/size checks, state transitions, duplicate acknowledgement semantics (including after generation completion), publication-time failure/shutdown behavior, and the documented time-comparison rule. These are remaining specification details, not a reopening of the approved scientific/CMA design.

Implemented separate cma_protocol.py framing, cma_exchange.py activation/timing/scoring checks, and cma_server.py persistent TCP service with bounded queues and a single CMA owner. Added protocol documentation and real TCP fake peers. Baseline attempts on login shell exposed missing C++ headers/compiler setup; with README environment, focused CMA/scoring/transport suite passed 326 tests. User then required debug-gpu for test execution: all further tests, including repeated final verification, will run there. No solver runs.

Final verification (all subsequent test execution on debug-gpu as requested): Slurm job 6191746, d-7-5-2, 326 passed in 57.81s. Expanded final run: job 6191768, d-7-5-2, 400 passed in 65.60s. Command inside allocation with README CPU compiler/header/thread/TMPDIR environment: .venv/bin/python -B -m pytest tests/test_cma*.py tests/test_returns.py tests/test_device_returns.py tests/test_training_reporting*.py tests/test_live.py tests/test_live_protocol.py tests/test_live_faults.py tests/test_live_shutdown.py -q. Allocation: srun --account=default_group --partition=debug-gpu --nodes=1 --ntasks=1 --cpus-per-task=4 --mem=16G --time=00:15:00 bash --noprofile --norc -c <environment and pytest command>. No GPU allocation, native solver execution, or real flow runs.

Evidence: TCP peers exercise uneven/out-of-order/concurrent generations, snapshot decoding, activation acceptance, positive independently computed receipts, duplicates including across generations, conflicting/stale/misassigned identities, malformed/nonfinite/scoring/timing/count failures, all three timeout classes, explicit idle waiting, worker errors, disconnects and cancellation while publication is blocked. Direct fixtures reject incomplete/corrupted/incompatible snapshots and verify fixed-DT temporal means versus instantaneous errors. Framing fixtures test structural bounds, JSON/checksum failures, bounded nonreading-peer stop, and the synchronized failure/write gate. An active evaluation deadline continues even if a duplicate queues behind another worker storage call. Existing CMA/storage/transport/scoring/reporting regressions pass.

Handoff: docs/cma-exchange.md specifies closed schemas, framing/version/ceilings, no-poll waiting, duplicate acknowledgement/state rules, bounded queues, failure/shutdown while synchronous publication is busy, and the qualified binary64 repeated-addition timing bound. TASK-064 must verify native counter arithmetic and actual lifecycle sampling; aggregate reports alone cannot establish these. TASK-065 supplies expected registration settings and the controller factory/launcher wiring. Existing RL transport restrictions were unchanged.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the versioned CMA-only persistent TCP exchange, production registration/activation/timing/bin-summary admission, independent positive profile fitness, and bounded single-owner scheduling/failure/stop handling. Documented native-facing contracts and executable fixtures in docs/cma-exchange.md. Verified 400 CMA/storage/scoring/reporting/transport tests on debug-gpu (Slurm 6191768); no solver runs. Native endpoint/lifecycle and launcher remain TASK-064/065.
<!-- SECTION:FINAL_SUMMARY:END -->
