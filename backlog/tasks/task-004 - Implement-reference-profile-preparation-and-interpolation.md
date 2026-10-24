---
id: TASK-004
title: Implement reference-profile preparation and interpolation
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-1
milestone: m-0
dependencies:
  - TASK-001
references:
  - implementation_plan.md
type: task
ordinal: 4000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.4. Source: implementation_plan.md §§5, 9, and §8 Stage 1.

Stable cell references and denominators are necessary for comparable episode returns. Own source format, coordinate conversion, units, coverage and optional half-profile mapping. Exclude solver-time statistics.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Linear point interpolation supplies fixed U_ref per scored cell without silent extrapolation; explicit symmetry mapping preserves separate upper/lower statistics.
- [ ] #2 Denominators equal max(abs(U_ref), U_floor); floor is finite, positive, fixed across episodes and defaults to 1.0 in scoring units, not friction velocity.
- [ ] #3 Artifact records source hash, units, mapping, interpolation method and compatible mesh/population identity.
- [ ] #4 Fixtures verify interpolation, coverage failures, nonfinite inputs, unit/mapping validation and normalization-floor behavior.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
