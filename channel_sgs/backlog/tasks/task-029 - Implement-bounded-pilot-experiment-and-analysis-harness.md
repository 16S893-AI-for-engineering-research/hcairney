---
id: TASK-029
title: Implement bounded pilot experiment and analysis harness
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
labels:
  - stage-6
milestone: m-5
dependencies:
  - TASK-028
  - TASK-027
references:
  - implementation_plan.md
type: task
ordinal: 29000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M6.4. Source: implementation_plan.md §8 Stage 6; §§4–6, 9, and §8 Stage 6.

Pilot conclusions require comparable DSM/evaluation records and variability diagnostics. Own a bounded experiment matrix, analysis and any explicitly required pilot-only statistics. Exclude production execution and broad tuning.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Validated experiment configurations specify DSM-versus-learned comparison, warmup/collection sensitivity, subwindow/episode variability and fixed resource/run budgets.
- [ ] #2 Required subwindow statistics are retained explicitly; nonlinear error aggregates are not falsely reconstructed from profile means or insufficient summaries.
- [ ] #3 Synthetic fixtures verify sensitivity/variability, clipping/cap, independent evaluation-cost and comparison outputs with consistent references/units/objectives.
- [ ] #4 Analysis documents finite-window bias, dependence of rows sharing returns and limits on causal/convergence claims; no plot styling or presentation work is required unless separately scoped.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
