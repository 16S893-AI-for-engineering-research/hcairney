---
id: TASK-021
title: Implement live framing and bounded delivery
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-014
references:
  - implementation_plan.md
type: task
ordinal: 21000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M5.1. Source: implementation_plan.md §§6–7, 9, and §8 Stage 5.

Transport must carry existing local codecs safely without becoming a second learning protocol. Own wire version/handshake, framing/checksums, limits, backpressure, acknowledgements and retry identity. Exclude training orchestration. Reference protocol/live_client patterns in §7 are inspection-only.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Local framing/handshake transports DPG snapshots and episode artifacts with explicit versions, identities and integrity checks.
- [ ] #2 Message/chunk/allocation bounds and backpressure prevent unbounded sender/receiver memory.
- [ ] #3 Fake-peer tests cover truncation, malformed/oversized frames, corruption, retries, conflicts and blocked delivery.
- [ ] #4 Transport preserves pending/completed distinctions and does not impersonate or modify legacy smarties protocols.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
