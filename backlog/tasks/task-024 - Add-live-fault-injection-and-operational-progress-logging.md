---
id: TASK-024
title: Add live fault injection and operational progress logging
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-022
  - TASK-023
references:
  - implementation_plan.md
type: task
ordinal: 24000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M5.4. Source: implementation_plan.md §8 Stage 5; §§3, 6–7, and §8 Stage 5.

Failure semantics must be explicit before trusting a live training run. Own focused fault tests and logs across the service/client boundary. Exclude durable checkpoint recovery handled in Stage 6.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Tests inject learner failure, solver failure, disconnects, malformed data, conflicting retries and bounded-delivery stalls.
- [ ] #2 Failures cannot silently advance training, admit partial episodes or duplicate update transactions; abort/retry outcomes are documented.
- [ ] #3 Progress/error logs identify episode, environment, phase, snapshot/base version and delivery/update state without unbounded logging.
- [ ] #4 Small fake-peer tests plus a bounded available integration smoke test distinguish verified paths from blocked infrastructure checks.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
