---
id: TASK-022
title: Implement Python boundary orchestration and update deduplication
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:16'
updated_date: '2026-10-30 15:51'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-021
  - TASK-020
  - TASK-007
  - TASK-008
references:
  - implementation_plan.md
  - docs/live-transport.md
  - docs/offline-learning.md
type: task
ordinal: 22000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M5.2. Source: implementation_plan.md §§3, 6–7, and §8 Stage 5.

Duplicate-safe replay alone cannot prevent duplicated training updates. Own synchronous admission/update/behavior-publication transactions and progress identities. Exclude solver adapter and persistent restart recovery.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Service admits each new complete training episode, inserts it into replay and records handoff, attempts exactly one configured training cycle, then samples the next behavior actor and publishes its immutable snapshot in explicit boundary order. A not_ready result performs no updates but still produces the next behavior. A failed cycle stops publication and advancement without automatic retry or rollback.
- [x] #2 Transaction identity prevents repeated delivery, status requests and same-process reconnect retries from repeating replay insertion, training, seed consumption or snapshot creation, including after payload release and replay eviction. Identical retries return the recorded outcome; conflicting contents under the same episode identity fail explicitly.
- [x] #3 Incoming episode provenance must match the policy authorized for that episode. Base actor version, behavior identity, deployment hash and noise rule/seed/scale remain distinct and are checked through fake-solver multi-episode tests; identity consistency is not claimed as independent proof of solver execution.
- [x] #4 Service waits/fails explicitly on incomplete/conflicting data; no asynchronous or multi-environment training is introduced.
- [x] #5 Live boundary orchestration consumes bounded in-memory contents through non-archiving admission, inserts replay and records handoff before releasing/authorizing release of episode buffers; no mandatory payload files or disk fallback, and retries after release do not repeat insertion or updates.
- [x] #6 In-memory snapshot publication/retry ownership, receive-to-replay conversion overlap and explicit boundary/training waits are bounded and tested. Live settings require a finite episode limit, sufficient bounded transaction/transport retry history, the existing configurable replay capacity with an explicit finite byte budget, and a boundary deadline/status-request interval separate from active-transfer deadlines. Limits and allocation failures stop explicitly; process restart never treats admission history as restored volatile state.
- [x] #7 Base actor version advances once after a successfully completed cycle containing actor updates; it does not advance for not_ready or successful critic-only cycles. Partial failures stop the service without publishing another policy and retain reports of completed steps without claiming rollback.
- [x] #8 Initial configurable Gaussian parameter-noise scale is 0.01. Behavior seeds derive reproducibly from an explicit exploration root seed and behavior counter starting at zero, separate from replay sampling and model initialization. Only creation of a new behavior, including during replay warmup, consumes a seed; retries reuse the exact retained snapshot bytes. Resolved noise/seed rules and provenance are serialized and tested.
- [x] #9 A new service run requires an explicit fresh run identity and unused admission location; existing admission history cannot restore volatile learning state or authorize automatic continuation after process restart. Content validation, replay handoff, training complete/not_ready, next snapshot ready and solver activation are distinct outcomes. Snapshot receipt is not activation; at most current/next encoded snapshots are retained, superseded bytes are released only after activation confirmation, and historical retry identities remain bounded. Verify the Python side with a fake solver; real solver wait/install/resume integration remains TASK-023.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a sequential Python boundary owner composing existing admission, replay, offline cycles and in-memory snapshots. Define split handoff/advance/status/activation calls so replay release precedes synchronous training and status calls cannot train.
2. Enforce fresh run/admission startup, serialized explicit settings, deterministic SHA-256 exploration seed derivation, finite trajectory/history, replay/conversion/snapshot budgets and separate boundary waits. Add bounded replay insertion preflight shared with insertion.
3. Test-first fake-solver progression with actual admission/replay/learners, immutable snapshots, policy provenance, warmup/version changes, replay eviction/retries, conflicts/incomplete inputs, activation ownership and partial failures/deadlines/allocation limits.
4. Document Python-side conversation/startup and TASK-023 adapter handoff; run focused/full/base-isolation checks and finalize verified scope only.
Budget before tests: CPU only, one numerical thread, <=300s per command, <=15min total execution, <=2GiB virtual memory, <20MiB evidence/output excluding existing test temporary fixtures. No GPU/CFD/native rebuild or expensive validation. Small synthetic four-cell packages; no production payload allocation.

Resolved implementation details: Python wire-v1 BOUNDARY kind9 with closed commands; split handoff/advance allows sender release before synchronous training; bounded poll_status preserves one deadline. Final finite boundary creates its next behavior but finish confirms receipt without installing/authorizing another episode. Separate default128MiB history safeguard supplements transport/replay accounting. Existing pytest regressions compile tiny CPU host helpers despite the initial no-native-rebuild wording; no external solver/device rebuild or native source changes occurred, and actual CPU/time/memory/output limits were respected.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved TASK-021 in-memory live-path handoff (requirements only; no implementation): use bounded MemoryContents with admit_contents/non-archiving admission, then successful replay insertion and recorded handoff before authorizing both sides to release encoded episode bytes. No mandatory live episode/snapshot payload files or silent disk fallback. Retain lightweight transaction identities/results after buffer release so lost acknowledgements/reconnect retries do not reinsert replay, rerun updates or publish inconsistent snapshots. Separate replay-handoff confirmation from transport receipt/validation, update completion and solver activation. Publish snapshot bytes in memory and retain them while required for installation/retry. Default episode-content ceiling is configurable 256 MiB; separately bound receive/replay-conversion overlap and pending snapshots; preflight and allocation errors fail explicitly. Process restart recovery remains unsupported: admission history alone cannot restore volatile replay/training state. Define legitimate boundary/training wait behavior separately from transport no-progress deadlines. Optional timing may add training/publication durations without changing artifact identities. Multiple solver environments feeding one learner is a future goal, not current scope. See TASK-021 approved design notes for full transport/settings contracts. Existing offline paths and bookkeeping/checkpoints are distinct from payload retention.

User-approved conversation clarification (requirements only; implementation is not authorized by this update).

Purpose and existing-code handoff
- TASK-022 joins bounded live delivery to admission/replay, the existing explicit offline training cycle, and immutable next-behavior publication. One sequential Python owner coordinates one solver environment at episode boundaries; no new learning algorithm, asynchronous training, multi-environment scheduling, solver adapter or persistent restart recovery.
- Review current prerequisite handoffs and code before implementation: docs/{live-transport,episode-admission,replay,offline-learning,actor-pretraining,dpg-snapshots}.md; src/channel_sgs/{live,live_snapshots,admission,replay,offline_learning,actor_pretraining,snapshots,snapshot_export}.py. Reuse memory codecs and existing learning APIs; preserve optional dependency boundaries and offline workflows.
- Replay.insert rejects duplicate currently retained identities, not every historical insertion after eviction. Admission history does not track training. Neither replaces boundary transaction history.

Transaction identity and policy consistency
- Scope work to an explicit fresh run, environment and episode, bound to the validated content identity. Never identify completed work by TCP connection number, path or policy hash alone: a replacement connection may be delivering the same episode.
- Track replay handoff, cycle outcome and the next snapshot under that transaction. Identical delivery, status requests, lost replies and same-process reconnects return existing outcomes; they never repeat replay insertion, updates, noise sampling or snapshot creation. Conflicting content under the same episode identity fails explicitly, including after release or replay eviction.
- Check incoming episode deployment provenance against the policy previously authorized for that episode: base version, behavior identity, deployment hash and noise rule/seed/scale. These identities remain distinct. This checks reported consistency, not independent proof of solver execution.

Training and base-version rules
- For each new complete training episode: non-archiving admission, successful replay insertion and recorded handoff, then exactly one configured OfflineLearner.run_cycle attempt, then creation/publication of the next frozen behavior. Below readiness, record not_ready and publish the next behavior without model updates.
- Reuse configurable training defaults: minimum 8 retained complete episodes, batch 256, 8 critic updates followed by 1 actor update, fresh replay sample per step. Do not reopen settled optimizer or learning contracts.
- Advance base-actor version once after a successfully completed cycle containing actor updates. Do not advance for not_ready or successful critic-only cycles. Version is not an optimizer-step counter, episode ID or behavior identity.
- A failed cycle stops the service for review without publishing another policy. Preserve partial-cycle reports: earlier updates and even a failing post-step operation may already have changed state. No automatic training retry, rollback, skip or continuation.

Exploration and immutable publication
- Initial configurable Gaussian parameter-noise scale: 0.01, serialized in resolved settings and snapshot provenance. This starting setting does not establish CFD safety.
- Configure an exploration root seed and deterministically derive each behavior seed from it plus a behavior counter starting at 0. Keep this stream separate from replay sampling and model initialization. Exact derivation is an implementation choice to document and test.
- Consume one counter/seed only when creating a genuinely new behavior, including during replay warmup. Record its seed and scale. Reconnects/repeated requests reuse the existing result and exact encoded snapshot bytes; never resample noise.
- Build a frozen non-aliasing behavior copy of the current base actor and use existing in-memory snapshot encoding, retaining original actor-origin provenance after learner updates. Retain at most current/next snapshot bytes while needed for delivery, installation and retries. Release superseded bytes only after activation confirmation; preserve lightweight historical identities/results, and never treat an old released snapshot retry as authorization to reinstall it.

Boundary conversation and waits (shared contract with TASK-023)
- Explicitly distinguish: content validated; replay handoff complete; training complete or not_ready; next snapshot ready; solver snapshot activated. Existing transport ACKs do not imply higher-level success.
- Content validation alone does not authorize buffer release. After successful admission and replay insertion, record replay handoff before authorizing both sides to release encoded episode bytes. Drop borrowed content/iterator references too. This can release large episode bytes before training finishes. No mandatory episode/snapshot payload files, automatic archive or disk fallback.
- After handoff, solver uses bounded status requests while waiting. Requests inspect transaction progress and never trigger another update. Keep orchestration/training synchronous; this does not authorize background learning. Exact message/state names and sequential request servicing are implementation details to resolve with TASK-023.
- Retain active-transfer no-progress deadlines separately from a configurable boundary deadline covering training/publication and an explicit status-request interval. Do not run an ordinary transport receive as an unlimited training wait. Serialize numerical settings; they are not scientific requirements. Same-process reconnects query the same transaction. Training failure, exhausted deadlines/retries or installation failure stops advancement; never silently continue on an old policy.
- TASK-022 defines and fake-solver-tests its side; TASK-023 owns real solver collection, wait/install/resume and activation reporting. No actual solver integration claim from TASK-022 tests.

Capacity, memory and bounded history
- Reuse the existing configurable whole-episode replay capacity and byte safeguard; do not introduce a second replay capacity. Capacity must satisfy training readiness, and live operation requires an explicit finite replay byte budget.
- Separately enforce the existing encoded episode ceiling (default configurable 256 MiB), receive-to-replay conversion overlap allowance and bounded current/pending snapshots. Preflight required arrays/metadata/scratch before allocation, including retained replay/eviction overlap. Allocation and incompatible-budget failures stop explicitly, without disk fallback.
- Require a finite max_episodes for the initial live run. Size both transaction history and transport retry-record limits to cover the supported trajectory, including initial publication where applicable. Existing default transport history is 64 records and fails closed at exhaustion; it is not unlimited.
- Retain lightweight completed transaction identities/results for that supported run length, even after payload release or replay eviction. Never silently evict safety history or let replay eviction permit repeated learning. Fail explicitly at configured limits. Small tests use explicit tiny capacities and exercise eviction/retries; final production capacity is not needed to implement this task.

Startup and restart boundary
- Each new service run has a fresh run ID and unused admission directory, e.g. runs/live-001/admission versus runs/live-002/admission. Do not clear or overwrite previous records. Define startup actor loading, critic/replay construction and first-snapshot publication explicitly.
- A replacement socket while the same service remains alive stays in the same run and does not require flow reset. Restarting Python does not resume the old run automatically. Persistent admission records alone cannot restore replay, optimizers, solver state or boundary transactions; reject reuse as restored live state. Scientific continuation/recovery belongs to later checkpoint tasks.

Implementation readiness and verification
- No major design decisions remain. Implementer may resolve/document message names and states, seed derivation, configuration layout/startup checks, memory accounting/release details, and small-test resource settings before coding/testing. Record the implementation plan through Backlog before source work and declare CPU/time/memory/output budgets before tests.
- An actual live-run configuration must explicitly supply actor artifact, run ID/fresh admission location, exploration root seed, noise scale, replay capacity/byte budget, finite episode limit with matching safety history, boundary deadline and status interval. Production tuning is not required for small implementation tests.
- Fake-solver multi-episode tests must cover exact ordering and provenance, readiness/critic-only version behavior, repeated/lost responses and reconnects before/after release, replay eviction, history limits, incomplete/conflicting input, partial training failures, immutable snapshot retries, activation/release ownership and memory/wait limits. Use actual admission/replay/learner composition where appropriate, not only mocks. Save resolved settings and exact bounded commands/results; distinguish implemented, small-test verified, long-run verified and blocked checks.
- This update records agreed requirements only. Keep To Do and unassigned; leave acceptance criteria and Definition of Done unchecked. No implementation plan, source changes, numerical tests, GPU/CFD runs, restart support or milestone completion is claimed. Implementation requires a separate user request.

Implemented sequential BoundaryService and Python BoundarySession control extension (wire kind9, native support remains TASK-023), split replay handoff/release then one explicit synchronous advance; status never trains. Added shared Replay.insertion_budget, fresh admission/run markers, resolved settings, SHA256 root:counter exploration stream, current/next snapshot activation ownership, finite episode/history/replay/overlap/snapshot/deadline safeguards and partial-failure latching. Initial intended missing-module red; prerequisite baseline311 passed58.94s. Current focused360 passed65.51s including49 new boundary cases. Initial full1267 passed/182 existing opt-in skips96.79s; isolated base wheel771 passed/290 optional/native skips7.16s. Final documentation/refinement checks pending. Socket test first exposed invalid cross-thread SQLite test setup; fixed fake solver to be the helper thread and kept service/admission/startup on one sequential owner, without weakening production ownership. No GPU/CFD/native source changes or expensive execution.

Completed authorized implementation. Changed paths: src/channel_sgs/{boundary,boundary_protocol,live,replay}.py; tests/test_boundary.py; tests/fixtures/boundary-settings.json; docs/live-boundary.md; docs/live-boundary-validation.md; docs/live-transport.md; docs/replay.md; README.md. No reference/legacy/native source or dependency changes. Full exact resource-wrapped commands, acceptance-evidence mapping, settings and TASK-023 handoff are in docs/live-boundary{,-validation}.md. Local ignored evidence/task022 (~200KiB) retains red/baseline/intermediate/final logs, resolved synthetic/artifact settings and tiny actual fitted actor.
Final verified results: focused361 passed67.64s, including50 new boundary cases; full1268 passed/182 existing opt-in skips93.77s; dependency-free installed wheel771 passed/290 optional/native skips8.96s on Python3.11.5. pip check, changed Python ast.parse and git diff --check pass. Numerical environment Python3.13.13/NumPy2.5.4/torch2.14.1+cpu, one numerical thread, <=300s/command,2GiB virtual memory; total tests within900s. Budget-wording correction: existing transport/full pytest suites automatically compiled existing tiny CPU host test helpers, contrary to the plan wording no native rebuild. No external solver/device rebuild was run; no native source changed; helpers stayed within CPU/time/memory/output limits.
Resolved ownership: one sequential Python service; checked from_artifact startup or explicitly supplied loaded actor/origin; unused admission root plus exclusive sibling run-ID marker; serialize live-settings.json before initial behavior publication. No restoration of volatile replay/optimizers/transactions from SQLite. Non-archiving complete admission/provenance checks then replay preflight/insertion, record handoff, drop content borrows and release receive buffers before returning solver release authorization. Explicit advance makes one synchronous OfflineLearner attempt; status never trains. Below readiness still publishes next behavior. Complete actor-containing cycles increment base version once; critic-only/not_ready do not. Failed/partial cycles preserve successful steps and first error, latch service and never retry/rollback/publish another policy. Successful training followed by publication/deadline failure preserves effects/version without rollback claims.
Duplicate safety: run/environment/episode/content-bound lightweight transactions survive byte release and replay eviction. Repeated handoff/advance/status, framed lost responses and same-process socket replacements do not reinsert, update, sample seeds or encode snapshots. Independent deployment metadata/hash authorization checks retain distinct base version, behavior identity, origin and noise rule/seed/scale; consistency is not proof of solver execution. Snapshot receipt is not activation. At most current/next encoded buffers; release old bytes only after explicit activation, retained historical activation outcomes never reinstall released policies. Final configured episode still trains/publishes next behavior; finish records final receipt without activation/extra episode and may retain both buffers to shutdown.
Resolved exploration: default configurable Gaussian parameter scale0.01; SHA256(b"channel_sgs_exploration_v1\0"+ASCII(root:counter)), first8bytes little-endian modulo2^63; counter0 onward, independent replay/model/process RNG, one increment per new published behavior including warmup. Immutable byte-identical retries and retained original actor-artifact provenance after updates. Actual artifact load/behavior-copy/encode reconstruction is tested separately from manufactured source-hash fixture.
Capacity/waits: finite max_episodes/transaction history; transport retry_records>=max_episodes+1, max supported4095 episodes. Existing replay capacity/readiness plus explicit finite byte budget; new shared insertion_budget exposes old+incoming+scratch accounting and separate transport conversion-overlap check before allocation. Separate history_bytes default128MiB with serialized conservative count/object reservation; snapshot/control-report preflight and explicit allocation failures. Serialize transport reservation+history+replay accounting, excluding runtime/learner workspace/RSS guarantees. Initial install and handoff-through-next-install deadlines are finite; synchronous computation checked between operations, not preempted or rolled back. boundary_request advance uses bounded boundary wait rather than active-transfer timeout; poll_status spaces one status request and preserves original reconnect deadline. Native kind9 support and real collection/wait/install/resume remain TASK-023.
Verification scope: actual admission/replay/CPU actor+critic, four episodes/capacity2 warmup+eviction, retries/conflicts/provenance/incomplete input, pre/post-step/publication/allocation failures, versions/seeds, activation/release/history/memory/deadline/fresh-run limits, actual framed fake-solver reconnects and actual tiny actor loading. Implemented and small-CPU verified only. No blocked in-scope check; no GPU/CharLES/CFD, production RSS/learning safety, long-run qualification or restart verified. No longer TASK-022 run is deferred, so no fabricated production launch/resume config. Future expensive validation requires explicit approval and its owning task checked configuration/resources/commands/artifacts/pass-fail handoff; later milestone gates are not claimed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented sequential Python boundary orchestration with non-archiving replay handoff/release, exactly one duplicate-safe training attempt, authorized deployment provenance, deterministic immutable behavior publication, bounded history/memory/waits and explicit activation ownership. Fresh runs cannot resume from admission history. Verified50 boundary cases,361 focused tests,1268 full passes/182 existing skips and dependency-free wheel771 passes/290 optional skips. API/settings/wire-kind9 and TASK-023 handoff: docs/live-boundary.md; exact checks/scope: docs/live-boundary-validation.md. No real solver/GPU/CFD/long-run/restart claim.
<!-- SECTION:FINAL_SUMMARY:END -->
