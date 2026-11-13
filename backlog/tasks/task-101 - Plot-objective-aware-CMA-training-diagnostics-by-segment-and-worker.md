---
id: TASK-101
title: Plot objective-aware CMA training diagnostics by segment and worker
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-13 17:53'
updated_date: '2026-11-13 17:54'
labels: []
dependencies: []
ordinal: 97000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA training CSVs need run-wide plots matching the saved training objective, including equal-bin weighting. Existing single-CSV cumulative plots do not accept CMA evaluation identities.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Both requested scripts discover segments and workers and save distinct cumulative and instantaneous plots under segment/diagnostics/worker.
- [ ] #2 Saved objective selects equal-bin or volume errors without guessing; unsupported or missing objective and malformed data give clear errors.
- [ ] #3 Tests cover objective calculations, evaluation grouping, output discovery and command-line plotting; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse existing CSV readers and figures, adding explicit CMA evaluation grouping to the cumulative reader.
2. Add shared run discovery and saved-objective detection plus two command-line entry points; preserve nested input paths to prevent collisions.
3. Test weighting, grouping, discovery, failure messages, and both CLI outputs; document usage and smoke-test the supplied run.
<!-- SECTION:PLAN:END -->
