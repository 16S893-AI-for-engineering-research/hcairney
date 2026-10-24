---
id: TASK-018
title: Implement critic-only terminal regression
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-017
  - TASK-007
references:
  - implementation_plan.md
type: task
ordinal: 18000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.3. Source: implementation_plan.md §§4, 6–7, and §8 Stage 4.

The critic fits executed actions to fixed terminal returns, not bootstrap targets. Own independent critic model/optimizer and critic-only update API. Exclude actor optimization and CFD.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Loss is mean squared error Q(critic_obs, stored executed action) versus fixed return, with independent critic parameters/optimizer.
- [ ] #2 All critic feature schemas including coordinate-only Q(eta,a) are supported and action dependence is exercised.
- [ ] #3 Analytic/small toy regression checks verify loss and gradients; actor parameters remain unchanged.
- [ ] #4 Inputs are detached from solver graphs; no target networks, next-state, discount recursion or bootstrap endpoint requirements exist.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
