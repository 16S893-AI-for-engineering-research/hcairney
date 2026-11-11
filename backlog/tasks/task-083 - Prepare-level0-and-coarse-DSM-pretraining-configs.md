---
id: TASK-083
title: Prepare level0 and coarse DSM pretraining configs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-11 05:30'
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
- [ ] #1 Four configs use separate case identities, datasets and actual available snapshot times; unavailable times are explicitly marked.
- [ ] #2 Fit budgets target about 24 training passes with appropriately reduced patience; configuration structure and paths are checked without extraction or fitting.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect existing configs, source manifests, mesh hashes and configuration parsers. 2. Create two extraction and two fit configs, retaining the shared actor contract. 3. Check settings and available source metadata; document pending snapshot times.
<!-- SECTION:PLAN:END -->
