---
id: TASK-114
title: Add Re950 and Re2000 level0 field-output precursor configurations
status: To Do
assignee: []
created_date: '2026-11-15 21:50'
labels: []
dependencies: []
ordinal: 112000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare separate input-collection configurations for offline CMA scale analysis using the existing Reynolds-specific precursors. Existing managed runs must remain untouched; preparation, solver launch, and offline analysis are outside this request.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Two new level0 precursor configurations preserve their existing Reynolds-specific actor, flow, forcing, diagnostics, and 3M-step schedule, with distinct valid run identities.
- [ ] #2 Both solver inputs export pi5 reconstruction fields including independent viscosity-check data every 250000 steps.
- [ ] #3 Focused checks cover the new configurations and documentation describes snapshot selection and separate preparation/launch.
<!-- AC:END -->
