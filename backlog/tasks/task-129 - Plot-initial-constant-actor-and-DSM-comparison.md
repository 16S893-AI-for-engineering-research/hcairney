---
id: TASK-129
title: Plot initial constant actor and DSM comparison
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-18 00:15'
updated_date: '2026-11-18 00:16'
labels: []
dependencies: []
ordinal: 126000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare the two Re2000 extended level0 precursor runs using collection-only endpoint means folded across both channel halves. The user confirmed that all velocity curves must share the reference centreline velocity.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script defaults to the requested runs and Re2000 reference, and produces three horizontal panels with the specified labels and velocity limits.
- [ ] #2 Velocity comes from collection-diagnostic.csv; coefficient and viscosity use only matching collection endpoints from conditional probes, excluding warmup and averaging both halves.
- [ ] #3 Tests cover endpoint selection, averaging, reference normalization and plot layout; script runs on both supplied runs.
<!-- AC:END -->
