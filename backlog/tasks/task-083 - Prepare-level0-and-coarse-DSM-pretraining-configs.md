---
id: TASK-083
title: Prepare level0 and coarse DSM pretraining configs
status: Done
assignee:
  - '@pi'
created_date: '2026-11-11 05:30'
updated_date: '2026-11-11 05:31'
labels: []
dependencies: []
ordinal: 81000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User requests separate extraction and fitting configs for the ongoing level0 and level0 coarse collections, with fitting passes comparable to previous cases. This is configuration preparation only; do not launch extraction, training or solver work. Unavailable snapshot times must not be invented.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Four configs use separate case identities, datasets and actual available snapshot times; unavailable times are explicitly marked.
- [x] #2 Fit budgets target about 24 training passes with appropriately reduced patience; configuration structure and paths are checked without extraction or fitting.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect existing configs, source manifests, mesh hashes and configuration parsers. 2. Create two extraction and two fit configs, retaining the shared actor contract. 3. Check settings and available source metadata; document pending snapshot times.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created four configs retaining the shared level2 actor contract. Update ceilings 18000/2200 correspond to 24.46/25.00 passes before exclusions; patience 1800/220 and evaluation intervals 100/10. Soft wall limits 3600 seconds are configuration values, not authorization to launch. Checked actual mesh SHA256, mesh mapping IDs/counts, split membership, available manifest step/time equality and both fitting parsers. Coarse extraction parser passes; level0 intentionally rejects pending time strings for steps 2300000, 2400000, 2500000 until manifests exist. No extraction, fitting or solver work performed. Backlog remote refresh failed due SSH authentication; local task operations succeeded.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Prepared and checked the four requested case-specific configs with reduced update budgets. Level0 needs three pending snapshot times replaced from completed manifests; coarse has all five actual times. Verification used configuration parsers and source metadata/hash comparisons only.
<!-- SECTION:FINAL_SUMMARY:END -->
