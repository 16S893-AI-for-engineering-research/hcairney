---
id: TASK-136
title: Add six r2ke-c01 actor precursor configs
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-19 07:05'
updated_date: '2026-11-19 07:05'
labels: []
dependencies: []
ordinal: 133000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare the five lowest-error actors from r2ke-c01 and its final generation-60 CMA mean using the existing Re2000 extended-level0 3m precursor settings. User approved configuration creation only, not preparation or submission.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Six distinct configs select the five ranked actors and generation-60 mean with verified hashes and saved contracts.
- [ ] #2 Base solver input and measurement settings are preserved; configs load and actors validate without preparing or launching runs.
- [ ] #3 Document actor provenance and config locations.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Extract the five ranked actors from retained CMA evidence and copy the verified final mean with its deployment contract into config-local policy bundles. 2. Clone the base precursor settings and solver input into six uniquely named configs, documenting source identities and hashes. 3. Load all configs, validate policy bundles and compare unchanged settings without preparing or launching runs.
<!-- SECTION:PLAN:END -->
