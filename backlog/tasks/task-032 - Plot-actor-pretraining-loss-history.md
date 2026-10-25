---
id: TASK-032
title: Plot actor pretraining loss history
status: In Progress
assignee:
  - '@codex'
created_date: '2026-10-25 23:20'
updated_date: '2026-10-25 23:21'
labels: []
dependencies: []
ordinal: 33000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Completed actor fits retain loss history but have no plotting command. Add a script for reviewing training and validation raw MSE against updates.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script plots both raw MSE series from a saved actor artifact and marks the selected update.
- [ ] #2 Usage and plotting dependency are documented; the script can save a plot without a display.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a standalone Matplotlib script reading saved history and selected_update, with PNG output and optional log scale. 2. Document the plotting extra and command. 3. Generate and inspect a plot from the completed production actor.
<!-- SECTION:PLAN:END -->
