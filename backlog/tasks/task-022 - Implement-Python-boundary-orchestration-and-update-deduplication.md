---
id: TASK-022
title: Implement Python boundary orchestration and update deduplication
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
updated_date: '2026-10-30 03:20'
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
- [ ] #1 Service admits a complete episode, runs the configured updates once, samples the next behavior actor and publishes its immutable snapshot in explicit boundary order.
- [ ] #2 Transaction identity prevents repeated delivery/reconnect retries from triggering duplicate updates or inconsistent next snapshots.
- [ ] #3 Base actor version, behavior identity, deployment hash and noise provenance remain distinct through fake-solver multi-episode tests.
- [ ] #4 Service waits/fails explicitly on incomplete/conflicting data; no asynchronous or multi-environment training is introduced.
- [ ] #5 Live boundary orchestration consumes bounded in-memory contents through non-archiving admission, inserts replay and records handoff before releasing/authorizing release of episode buffers; no mandatory payload files or disk fallback, and retries after release do not repeat insertion or updates.
- [ ] #6 In-memory snapshot publication/retry ownership, receive-to-replay memory overlap and explicit boundary/training waits are bounded and tested; process restart never treats admission history as restored volatile state.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved TASK-021 in-memory live-path handoff (requirements only; no implementation): use bounded MemoryContents with admit_contents/non-archiving admission, then successful replay insertion and recorded handoff before authorizing both sides to release encoded episode bytes. No mandatory live episode/snapshot payload files or silent disk fallback. Retain lightweight transaction identities/results after buffer release so lost acknowledgements/reconnect retries do not reinsert replay, rerun updates or publish inconsistent snapshots. Separate replay-handoff confirmation from transport receipt/validation, update completion and solver activation. Publish snapshot bytes in memory and retain them while required for installation/retry. Default episode-content ceiling is configurable 256 MiB; separately bound receive/replay-conversion overlap and pending snapshots; preflight and allocation errors fail explicitly. Process restart recovery remains unsupported: admission history alone cannot restore volatile replay/training state. Define legitimate boundary/training wait behavior separately from transport no-progress deadlines. Optional timing may add training/publication durations without changing artifact identities. Multiple solver environments feeding one learner is a future goal, not current scope. See TASK-021 approved design notes for full transport/settings contracts. Existing offline paths and bookkeeping/checkpoints are distinct from payload retention.
<!-- SECTION:NOTES:END -->
