---
id: TASK-012
title: Implement all-cell device means and terminal bin reductions
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-011
  - TASK-005
references:
  - implementation_plan.md
type: task
ordinal: 12000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.2. Source: implementation_plan.md §§3, 5–6, and §8 Stage 3.

Tracked rows cannot reconstruct nonlinear full-population returns. Own all-scored-owned-cell device accumulation and terminal statistics. Exclude tracked-row gathering and live delivery.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Collection starts with zeroed accumulators; accepted post-step velocities are timestep-weighted, excluding start velocity and warmup; actual duration/counts are recorded.
- [ ] #2 Device finalization computes cell-normalized absolute/squared errors, bin sums/volumes/counts, three return modes and diagnostic profile means with the frozen reference/bin mapping.
- [ ] #3 Small independent CPU fixtures reconstruct temporal means and all returns, including unequal volumes and distinct halves.
- [ ] #4 Scoring covers the declared full owned population independent of tracking, and allocation sizes are validated/bounded.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
