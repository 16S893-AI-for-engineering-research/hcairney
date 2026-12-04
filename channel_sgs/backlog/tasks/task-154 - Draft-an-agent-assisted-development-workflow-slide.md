---
id: TASK-154
title: Draft an agent-assisted development workflow slide
status: Done
assignee:
  - '@assistant'
created_date: '2026-12-03 06:35'
updated_date: '2026-12-03 07:04'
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
- [x] #1 A 16:9 figure distinguishes initial planning from the task loop and shows fresh agents for clarification, implementation, and walkthrough.
Show GPU and solver checks as task-dependent and give a documented project example in the handoff.
Provide SVG, PNG and generator; lint passes and the PNG is visually checked.
Match the CMA solver handoff slide capitalization, spell out specification, and show that agreed scope is recorded in the Backlog task before implementation.

- [x] #2 Show GPU and solver checks as task-dependent and give a documented project example in the handoff.
- [x] #3 Provide SVG, PNG and generator; lint passes and the PNG is visually checked.
- [x] #4 Match the CMA solver handoff slide capitalization, spell out specification, and show that agreed scope is recorded in the Backlog task before implementation.
- [x] #5 The title is Development Workflow, the Implement box omits usually, and the two sections use different colors.
- [x] #6 Box fills, outlines, padding, and heading treatment match the CMA solver handoff slide while keeping separate section colors.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Match the CMA slide’s heading capitalization and show how the agreed scope passes through Backlog to a fresh implementer.
2. Regenerate the slide, run lint and inspect the preview.

3. Apply the requested wording and use distinct palette colors for Project Setup and For Each Task; render and recheck.

4. Apply the CMA slide’s box styling to both section colors and check the regenerated preview.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Rendered and visually checked the 1920×1080 workflow slide. Lint reported zero findings. TASK-010 and docs/local-actor-validation.md supply the spoken example: development tests, a separately run native/GPU suite, and four short CharLES runs with independent CPU reconstruction of viscosity from exported fields; this does not establish long-run or physical validity.

Revised the headings to match the CMA slide and made the handoff explicit: clarification records the agreed scope in Backlog; a fresh agent implements from that task. Regenerated and visually checked the PNG; SVG lint again reported zero findings.

Renamed the slide Development Workflow, removed usually from Implement, and used blue for Project Setup and orange for For Each Task. Visually checked the regenerated slide; SVG lint reported zero findings.

Matched the CMA solver handoff box style with stronger fills, darker outlines and headings, and the same padding. Kept blue for setup and orange for per-task work. PNG visually checked; SVG lint reported zero findings.
<!-- SECTION:FINAL_SUMMARY:END -->
