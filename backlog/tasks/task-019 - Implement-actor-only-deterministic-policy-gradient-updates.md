---
id: TASK-019
title: Implement actor-only deterministic policy-gradient updates
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-018
references:
  - implementation_plan.md
type: task
ordinal: 19000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.4. Source: implementation_plan.md §§4, 6, and §8 Stage 4.

Actor learning needs the critic action gradient without changing critic parameters. Own actor-only update API and clipping derivative behavior. Exclude update scheduling/live orchestration.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Actor loss is negative mean Q(critic_obs, clip(actor(actor_obs), bounds)) with independent actor/critic observations.
- [ ] #2 Critic parameters stay frozen while its action gradient propagates to actor parameters; critic optimizer state is unchanged.
- [ ] #3 Analytic and finite-difference tests away from clipping kinks verify gradients; endpoint/out-of-range tests follow the recorded convention.
- [ ] #4 A bounded known-optimum toy test verifies update direction and behavior across supported observation combinations without claiming physical validity.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
