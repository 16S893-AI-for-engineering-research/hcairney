---
id: TASK-022
title: Implement Python boundary orchestration and update deduplication
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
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
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
