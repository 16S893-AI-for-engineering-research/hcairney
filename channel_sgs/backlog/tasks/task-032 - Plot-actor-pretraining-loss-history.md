---
id: TASK-032
title: Plot actor pretraining loss history
status: Done
assignee:
  - '@codex'
created_date: '2026-10-25 23:20'
updated_date: '2026-10-25 23:22'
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
- [x] #1 Script plots both raw MSE series from a saved actor artifact and marks the selected update.
- [x] #2 Usage and plotting dependency are documented; the script can save a plot without a display.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a standalone Matplotlib script reading saved history and selected_update, with PNG output and optional log scale. 2. Document the plotting extra and command. 3. Generate and inspect a plot from the completed production actor.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Generated artifacts/production-actor-loss.png from the completed production actor and visually inspected both curves and selected-update marker (48400). Also generated a logarithmic plot to /tmp/production-actor-loss-log.png. CLI help, pip check, and git diff --check passed. Plotting extra installs Matplotlib and its NumPy dependency; training code is unchanged.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_pretraining_loss.py for full-split training/validation raw MSE versus update, selected-update marker, custom image output, and optional logarithmic scale. Documented usage and optional plotting dependencies. Verified on the completed production artifact with linear and logarithmic PNG output and visual inspection.
<!-- SECTION:FINAL_SUMMARY:END -->
