---
id: TASK-095
title: Extract readable CMA scale analysis reports and plots
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-13 03:43'
updated_date: '2026-11-13 03:43'
labels: []
dependencies: []
ordinal: 92000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Saved scale artifacts contain results but are cumbersome to inspect. Add a standalone reporting script requiring only one scale artifact, with a minimal factual report and plots next to it. User explicitly excludes interpretation and recommendations; do not change sensitivity calculations.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 One artifact produces a Markdown report, CSV tables and four plot types in a fresh sibling directory without changing the artifact or requiring source inputs.
- [ ] #2 Tables and plots preserve parameter layout, sigma values, absolute-change statistics and exact wall-normal coordinates; support disabled diagnostics and arbitrary saved percentiles.
- [ ] #3 Tests cover numerical extraction, malformed artifacts, output protection and CLI exports; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Test artifact-only extraction with independent coordinate/statistic expectations. 2. Implement script with artifact validation, factual Markdown/CSV and four headless plot types; exact-y scatter avoids unrecorded spatial averaging. 3. Add disabled-diagnostics, zero-response, integrity/output-protection and CLI export tests. 4. Document usage and generate/inspect reports for both real artifacts.
<!-- SECTION:PLAN:END -->
