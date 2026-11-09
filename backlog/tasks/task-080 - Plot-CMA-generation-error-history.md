---
id: TASK-080
title: Plot CMA generation error history
status: In Progress
assignee:
  - '@codex'
created_date: '2026-11-09 20:32'
updated_date: '2026-11-09 20:32'
labels: []
dependencies: []
ordinal: 78000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a quick view of CMA search progress directly from a run directory, without manually inspecting segment journals.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script plots completed-generation minimum, mean and maximum errors with a shaded range and cumulative best line.
- [ ] #2 Default output is cma_history.png in the run directory; output override and optional display are supported.
- [ ] #3 Tests cover multiple segments, partial journals, invalid data and saved output.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Read completed summaries across segments in name order, using the later summary if a generation is repeated; ignore incomplete generations and torn final JSON lines. Plot minimum/mean/maximum with shaded range and cumulative minimum. Add CLI save/show options and focused parser/plot/CLI tests.
<!-- SECTION:PLAN:END -->
