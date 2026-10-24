---
id: TASK-023
title: Connect solver boundary wait install and resume
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-021
  - TASK-015
references:
  - implementation_plan.md
type: task
ordinal: 23000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M5.3. Source: implementation_plan.md §§3, 7, and §8 Stage 5.

Connect the proven offline lifecycle to the live client without resetting flow or refreshing weights mid-episode. Own solver-side integration only; exclude Python learner internals.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Solver delivers episode completion and waits at a boundary while retaining flow; only validated compatible snapshots can resume advancement.
- [ ] #2 Snapshot activation occurs before any new-episode action and refreshes prepared RHS/retained fields according to the audited lifecycle.
- [ ] #3 Scripted-client bounded tests prove immutable episode weights, correct provenance and no stale-policy prepared fields.
- [ ] #4 Single-rank/single-environment constraints and failure behavior are explicit; no per-cell Python callback is introduced.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
