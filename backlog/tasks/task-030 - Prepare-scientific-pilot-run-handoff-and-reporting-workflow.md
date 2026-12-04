---
id: TASK-030
title: Prepare scientific-pilot run handoff and reporting workflow
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
labels:
  - stage-6
milestone: m-5
dependencies:
  - TASK-029
references:
  - implementation_plan.md
type: task
ordinal: 30000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M6.5. Source: implementation_plan.md §8 Stage 6, and §8 Stage 6.

Provide an executable owner-neutral handoff rather than requiring an expensive scientific campaign within one session. Own run-readiness checks, resumable commands and evidence/report templates; exclude launching unapproved long runs, hyperparameter search and claims of physical validation.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Bounded dry-run/smoke checks validate pilot configurations, restart associations, artifact paths and analysis/report commands.
- [ ] #2 Handoff lists prerequisites, exact launch/resume/analysis commands, resource/runtime/storage budget, expected artifacts, success/failure checks and explicit approval requirement for longer runs.
- [ ] #3 Reporting workflow consumes independent evaluation and DSM records and covers sensitivity, subwindow/episode variation, clipping/caps, costs and scientific limitations.
- [ ] #4 Evidence ledger explicitly marks unexecuted runs and the Stage 6 scientific gate as pending; successful preparation or software tests are not described as convergence or physical validation.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->
