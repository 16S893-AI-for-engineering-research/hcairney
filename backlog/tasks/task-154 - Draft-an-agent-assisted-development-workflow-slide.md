---
id: TASK-154
title: Draft an agent-assisted development workflow slide
status: Done
assignee:
  - '@assistant'
created_date: '2026-12-03 06:35'
updated_date: '2026-12-03 06:37'
labels: []
dependencies: []
references:
  - implementation_plan.md
documentation:
  - docs/local-actor-validation.md
modified_files:
  - docs/figures/agent_workflow.svg
  - docs/figures/agent_workflow.png
  - docs/figures/agent_workflow.py
type: docs
ordinal: 150000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Show the class how a shared project plan became Backlog tasks and how fresh agent sessions helped clarify and review work. Use a project example to explain why development tests, GPU tests and checked solver runs are different kinds of evidence.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A 16:9 figure distinguishes one-time planning from the per-task loop and makes the two fresh-agent handoffs visible.
- [x] #2 Show GPU and solver checks as task-dependent and give a documented project example in the handoff.
- [x] #3 Provide SVG, PNG and generator; lint passes and the PNG is visually checked.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Draw the one-time plan-to-Backlog handoff above a four-stage task loop; mark the two fresh sessions and separate task-dependent GPU and solver checks from development tests.
2. Use TASK-010 as the spoken example. Render the slide, run lint and inspect the preview.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Rendered and visually checked the 1920×1080 workflow slide. Lint reported zero findings. TASK-010 and docs/local-actor-validation.md supply the spoken example: development tests, a separately run native/GPU suite, and four short CharLES runs with independent CPU reconstruction of viscosity from exported fields; this does not establish long-run or physical validity.
<!-- SECTION:FINAL_SUMMARY:END -->
