---
id: TASK-155
title: Draft a Task 10 workflow example slide
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-12-03 07:57'
updated_date: '2026-12-03 07:57'
labels: []
dependencies:
  - TASK-154
references:
  - implementation_plan.md
documentation:
  - docs/local-actor-validation.md
type: docs
ordinal: 151000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Add a companion to the development workflow slide for the class presentation. Show how clarification led to an optimized GPU path for the deployed model and distinguish device tests from the real solver checks.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Match the general slide structure and use the subtitle Example: Connecting Model Inference to CharLES.
- [ ] #2 Show the optimized GPU path as a clarification decision, and distinguish new GPU checks, regressions and the four solver configurations.
- [ ] #3 Provide a linted SVG, visually checked PNG and generator without changing the general slide.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Share the layout with the existing workflow generator and preserve the general slide output.
2. Fill the same boxes with the documented TASK-010 scope decision, implementation, tests, and limits. List the four configurations in the footer.
3. Render and lint both slides, confirm the general slide is unchanged, and inspect the new preview.
<!-- SECTION:PLAN:END -->
