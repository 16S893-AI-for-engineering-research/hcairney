---
id: TASK-155
title: Draft a Task 10 workflow example slide
status: Done
assignee:
  - '@assistant'
created_date: '2026-12-03 07:57'
updated_date: '2026-12-03 08:08'
labels: []
dependencies:
  - TASK-154
references:
  - implementation_plan.md
documentation:
  - docs/local-actor-validation.md
modified_files:
  - docs/figures/agent_workflow.py
  - docs/figures/agent_workflow.svg
  - docs/figures/agent_workflow.png
  - docs/figures/agent_workflow_task010.py
  - docs/figures/agent_workflow_task010.svg
  - docs/figures/agent_workflow_task010.png
type: docs
ordinal: 151000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Add a companion to the development workflow slide for the class presentation. Show how clarification led to an optimized GPU path for the deployed model and distinguish device tests from the real solver checks.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Match the general slide structure and use the subtitle Example: Connecting Model Inference to CharLES.
- [x] #2 Show the optimized GPU path as a clarification decision, and distinguish new GPU checks, regressions and the four solver configurations.
- [x] #3 Both slides use the same larger boxes and type while retaining a readable 16:9 layout.
- [x] #4 Provide linted SVGs, visually checked PNGs, and generators for both slides; retain the general slide wording.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Share the layout with the existing workflow generator and preserve the general slide output.
2. Fill the same boxes with the documented TASK-010 scope decision, implementation, tests, and limits. List the four configurations in the footer.
3. Render and lint both slides, confirm the general slide is unchanged, and inspect the new preview.

4. Enlarge the boxes and scale the fonts in the shared layout. Regenerate and visually check both 16:9 slides.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added the Task 10 companion using the shared workflow layout. Clarification explicitly records the optimized GPU path as an agreed decision. Distinguished 20 new native/GPU checks, 112 regressions, four solver configurations and the independent viscosity check. Both SVGs lint with zero findings; the new preview was visually checked and the original SVG and PNG hashes are unchanged.

On revision, increased type by 16% and enlarged the boxes in the shared 16:9 layout. Both previews were visually checked and both SVGs again reported zero lint findings. Slide wording is unchanged.
<!-- SECTION:FINAL_SUMMARY:END -->
