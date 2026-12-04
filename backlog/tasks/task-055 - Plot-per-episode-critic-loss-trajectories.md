---
id: TASK-055
title: Plot per-episode critic loss trajectories
status: Done
assignee:
  - '@pi'
created_date: '2026-11-05 22:08'
updated_date: '2026-11-05 22:10'
labels: []
dependencies: []
ordinal: 58000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare critic learning within each episode-triggered training cycle and across early versus late episodes using recorded training diagnostics.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script reads training-records.jsonl and plots every available critic trajectory, excluding actor steps and cycles without updates.
- [x] #2 Uses within-cycle critic iterations, coolwarm episode colours, a completed-episode colour bar, and log loss by default with a linear option.
- [x] #3 Tests cover extraction, invalid or empty data, plot contents, and command-line image export; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Follow existing standalone plotting-script conventions.
2. Test extraction of critic-only cycle trajectories, then implement it.
3. Test and add coolwarm plotting and CLI export with log/linear scales.
4. Document usage and verify against the supplied run.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Test-first extraction and plotting checks passed. All plotting tests: .venv/bin/python -m pytest tests/test_plot_*.py -q -> 151 passed. git diff --check passed. Exported and visually inspected critic-loss.png for the supplied live segment: 83 trajectories (run advanced since earlier inspection), coolwarm colour bar, log MSE, and within-cycle iterations. README documents usage and replay-batch interpretation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_critic_loss.py with all recorded critic trajectories, coolwarm episode colours, log loss by default, linear option, input validation, and safe headless image export. Added 11 focused tests and README usage. Verified 151 plotting tests and visually checked the supplied live-run export.
<!-- SECTION:FINAL_SUMMARY:END -->
