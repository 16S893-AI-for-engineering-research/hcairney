---
id: TASK-010
title: Integrate direct C_S² SGS coefficient application
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-009
references:
  - implementation_plan.md
type: task
ordinal: 10000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.5. Source: implementation_plan.md §§3–4, 7, and §8 Stage 2.

The new action must reproduce existing SGS conventions without being squared twice. Own project-local adapter coefficient path and RK retention audit. Exclude episode collection/live orchestration. Inspect cti_solver_ig_gpu.cu and charles_ig.cu anchors in §7; preserve smarties.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Adapter consumes clipped C_S² directly while preserving existing strain, filter-width, density, viscosity cap and RK-stage retention conventions.
- [ ] #2 Bounded equivalence tests show a=c² reproduces the old C_S=c behavior including caps and retained fields; no double squaring occurs.
- [ ] #3 Diagnostics distinguish mapped action, clipping and cap activity; capped viscosity is not mislabeled as unconstrained action.
- [ ] #4 Required solver hooks/build interface are documented; invalid deployment fails before use and legacy smarties regression checks remain valid or explicitly blocked.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
