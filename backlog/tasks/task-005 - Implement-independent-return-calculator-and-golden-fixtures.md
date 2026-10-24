---
id: TASK-005
title: Implement independent return calculator and golden fixtures
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-1
milestone: m-0
dependencies:
  - TASK-002
  - TASK-003
  - TASK-004
references:
  - implementation_plan.md
type: task
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.5. Source: implementation_plan.md §§5–6, and §8 Stage 1.

Later GPU collection needs an independent CPU oracle to catch incorrect averaging order. Own all initially supported return formulas and sufficient summary schema. Exclude device implementation and replay.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Calculator applies temporal mean per cell, normalized absolute or squared error per cell, then volume-weighted bin aggregation; upper/lower bins remain distinct.
- [ ] #2 Local-bin, global equal-bin and global volume returns match hand-computed unequal-volume fixtures; global volume is invariant to repartitioning the same cells.
- [ ] #3 Fixtures distinguish cell-error aggregation from error of spatially averaged profiles and average instantaneous error.
- [ ] #4 Versioned summaries retain per-bin absolute and squared normalized cell-error sums, volumes and counts; unsupported reference/normalization relabeling is rejected/documented.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
