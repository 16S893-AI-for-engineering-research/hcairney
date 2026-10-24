---
id: TASK-013
title: Implement deterministic tracked-cell selection
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-003
references:
  - implementation_plan.md
type: task
ordinal: 13000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.3. Source: implementation_plan.md §§5–6, 9, and §8 Stage 3.

Tracking should control data volume without altering the scored population. Own uniform and uniform-bin allocation, remainder/undersized-bin rules and fixed versus episode-wise resampling. Exclude GPU row gathering.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Uniform without-replacement and optional uniform-bin selections use eligible persistent IDs and seeds independent of noise/replay RNG.
- [ ] #2 Rounding/remainder allocation and undersized-bin handling are deterministic and reported; impossible requests fail clearly.
- [ ] #3 Selected IDs remain fixed during collection; fixed-run and deterministic episode-wise resampling modes are supported.
- [ ] #4 Fixtures cover uniqueness, repeatability, achieved per-bin counts, eligibility and unchanged scoring population.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
