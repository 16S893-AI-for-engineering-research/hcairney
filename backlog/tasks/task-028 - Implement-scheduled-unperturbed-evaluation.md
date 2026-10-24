---
id: TASK-028
title: Implement scheduled unperturbed evaluation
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
ordinal: 28000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M6.3. Source: implementation_plan.md §§3, 6; §8 Stage 6, and §8 Stage 6.

Scientific comparisons need evaluation records distinct from exploratory training. Own explicit base-actor evaluation scheduling, no-learning behavior and independent cost/provenance records. Exclude pilot analysis.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Scheduled evaluation uses the unperturbed base actor with the same declared action/collection contracts and continuing-flow lifecycle.
- [ ] #2 Evaluation does not enter training replay or trigger optimizer updates; training and evaluation counters/records are distinct.
- [ ] #3 Small tests verify no parameter noise, no model update and complete independent provenance/statistics/cost accounting.
- [ ] #4 Scheduling and post-evaluation continuation behavior are explicit and serialized, including any effects on RNG/counters.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
