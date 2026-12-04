---
id: TASK-136
title: Add six r2ke-c01 actor precursor configs
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-19 07:05'
updated_date: '2026-11-19 07:06'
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
- [x] #1 Six distinct configs select the five ranked actors and generation-60 mean with verified hashes and saved contracts.
- [x] #2 Base solver input and measurement settings are preserved; configs load and actors validate without preparing or launching runs.
- [x] #3 Document actor provenance and config locations.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Extract the five ranked actors from retained CMA evidence and copy the verified final mean with its deployment contract into config-local policy bundles. 2. Clone the base precursor settings and solver input into six uniquely named configs, documenting source identities and hashes. 3. Load all configs, validate policy bundles and compare unchanged settings without preparing or launching runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created six config-local policy bundles (actor.dpg, trusted-contract.json, provenance.json) so configs do not depend on retained worker directories. Verification with .venv/bin/python loaded all six using precursor.load_config, validated each with precursor._prepare_actor and snapshots.load_snapshot, matched policy bytes to original worker assignments/final mean, compared solver/measurement/memory/limits and shared inputs to the base, and checked byte-identical charles_ig.in files and unique run IDs/output paths. All passed. Shared mesh/mapping/reference inputs exist; no run directories were created. Each config README records actor identity, training score where available, hash, source, and configuration-only status. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added six Re2000 extended-level0 3m precursor configs for r2ke-c01 top-five actors and generation-60 CMA mean. Bundled exact policies and contracts, preserved base solver settings and schedule, and validated all configs and hashes without preparing or submitting runs.
<!-- SECTION:FINAL_SUMMARY:END -->
