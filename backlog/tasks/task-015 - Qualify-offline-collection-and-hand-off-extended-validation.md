---
id: TASK-015
title: Qualify offline collection and hand off extended validation
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-014
  - TASK-007
references:
  - implementation_plan.md
type: task
ordinal: 15000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.5. Source: implementation_plan.md §8 Stage 3; §§3, 5–6, and §8 Stage 3.

Join the frozen-policy components in one reproducible small-case test, not a production CFD campaign. Own integration harness and focused integration fixes; new capabilities are out of scope.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A documented bounded single-rank GPU/CharLES smoke case spans multiple episodes without resetting physical flow and records exact snapshot provenance.
- [ ] #2 Independent reconstruction verifies temporal means/returns, no warmup leakage, row/action alignment and full-population scoring.
- [ ] #3 Smoke checks include coordinate-only critic rows, deterministic tracking, complete chunks and bounded buffering.
- [ ] #4 Extended validation handoff supplies validated inputs, launch/resume and analysis commands, resources/runtime budget, artifacts and pass/fail checks; unexecuted gates remain pending.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
