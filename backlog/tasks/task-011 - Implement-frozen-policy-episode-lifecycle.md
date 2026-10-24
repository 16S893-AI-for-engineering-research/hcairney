---
id: TASK-011
title: Implement frozen-policy episode lifecycle
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-010
references:
  - implementation_plan.md
type: task
ordinal: 11000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.1. Source: implementation_plan.md §§3, 7, 9, and §8 Stage 3.

A continuous flow must move through policy activation, warmup, collection and waiting without stale prepared fields. Own fixed-timestep physical-duration validation, endpoint accounting and boundary refresh. Exclude reductions, row transport and learning. Collector/solver lifecycle references are listed in §7.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Warmup/collection durations resolve to whole steps with explicit validation rather than silent rounding; activation, inference and row cadence remain separate schedules.
- [ ] #2 One immutable policy spans warmup and collection; actions are recomputed each CFD step and no replay collection occurs in warmup.
- [ ] #3 Boundary activation invalidates/refreshes prepared RHS and retained fields as required before new-policy actions; waiting retains flow state.
- [ ] #4 Bounded state-machine/solver smoke tests demonstrate correct transitions, post-step endpoint convention and multiple episodes without physical reset.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
