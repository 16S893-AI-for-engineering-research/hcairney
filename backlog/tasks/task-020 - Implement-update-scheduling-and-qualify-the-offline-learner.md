---
id: TASK-020
title: Implement update scheduling and qualify the offline learner
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-019
references:
  - implementation_plan.md
type: task
ordinal: 20000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.5. Source: implementation_plan.md §6; §8 Stage 4; §9, and §8 Stage 4.

Compose independently verified update APIs into an explicit configurable training schedule. Own replay warmup, batch/update counts, order and learner diagnostics. Exclude live CFD and transport.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Critic-only and actor-only calls remain usable; configured ordering/counts and replay warmup are enforced exactly.
- [ ] #2 Diagnostics report losses, gradient norms, episode diversity, policy age, action sensitivity and saturation without treating rows as independent policy evaluations.
- [ ] #3 Bounded synthetic integration tests exercise all actor/critic observation combinations and all return assignments, parameter isolation and known toy behavior.
- [ ] #4 Resolved optimizer/sampling/schedule settings are serialized; tests execute without CFD/reference-project dependencies.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
