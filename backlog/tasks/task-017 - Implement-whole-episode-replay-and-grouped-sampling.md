---
id: TASK-017
title: Implement whole-episode replay and grouped sampling
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-016
references:
  - implementation_plan.md
type: task
ordinal: 17000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.2. Source: implementation_plan.md §6; §9, and §8 Stage 4.

Rows sharing an episode are not independent policy evaluations. Own whole-episode capacity/eviction and uniform-episode then uniform-row sampling with separate RNG. Exclude model updates.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Replay retains/evicts whole validated episodes under documented capacity policy; partial episodes cannot become sampleable.
- [ ] #2 Sampling chooses episode uniformly then row uniformly and is reproducible with a replay-specific RNG.
- [ ] #3 Tests use unequal episode sizes and deterministic/statistical fixtures to establish sampling and eviction behavior.
- [ ] #4 Document spatial distribution including stratified tracking; no automatic volume weighting is introduced; episode diversity/policy age metadata is available.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
