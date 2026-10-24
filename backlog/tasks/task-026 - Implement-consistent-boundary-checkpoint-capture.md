---
id: TASK-026
title: Implement consistent-boundary checkpoint capture
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
labels:
  - stage-6
milestone: m-5
dependencies:
  - TASK-025
references:
  - implementation_plan.md
type: task
ordinal: 26000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M6.1. Source: implementation_plan.md §8 Stage 6; §§3, 6, 9, and §8 Stage 6.

A learner-only checkpoint cannot restart a continuing simulation. Own the consistent-boundary handshake and complete checkpoint manifest associated with solver restart. Exclude restore execution.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Capture occurs at a documented consistent boundary with matching solver restart identity, episode/update transaction and policy provenance.
- [ ] #2 Checkpoint contains actor/critic/optimizers, replay or reconstructible references, all RNG states, counters, configuration/schema identities and required restart associations.
- [ ] #3 Atomic publication/integrity checks detect missing, corrupt or mismatched components; a learner-only artifact is not advertised as a flow restart.
- [ ] #4 Bounded fake-boundary and available solver smoke tests verify capture consistency; storage/resources and unsupported restart cases are documented.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
