---
id: TASK-118
title: Prepare Re2000 fresh-process magnitude CMA configs for review
status: Done
assignee:
  - '@pi'
created_date: '2026-11-16 01:35'
updated_date: '2026-11-16 01:38'
labels: []
dependencies: []
ordinal: 116000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User approved adapting the Re550 sigma-0.3 fresh-process template to Re2000 level0, using the explicit Re2000 artifact actor, existing 5M precursor flow and v3 magnitude scales. Scope is configuration and validation only; no preparation or training submission.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Separate Re2000 configuration uses approved inputs and retains template search, evaluation, resources and diagnostics with Re2000 physical settings.
- [x] #2 README documents inputs, evaluation settings and later submission; no training is launched.
- [x] #3 Configuration loading, input existence and actor-scale compatibility checks pass.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the Re550 fresh-process configuration into a separate Re2000 directory and change only case-specific inputs, physical settings and campaign identity. 2. Write review documentation with settings and later submission command. 3. Validate configuration, input paths, scale compatibility and differences without preparing or launching a campaign.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Validation using .venv/bin/python: strict config loading and all input/solver/forcing path checks passed; load_scales confirmed 129-parameter actor compatibility; mapping has 11 bins; retained settings and worker placement match template, with workers inheriting Re2000 flow. Solver diff contains only case comment, RE_TAU and forcing reference. Campaign directory remains absent: no preparation or launch. Related pytest run: 101 passed, 1 failed in untouched Re550 baseline test_level0_campaign_settings_and_budget (expects 400000 collection steps; existing config has 250000). System python lacks tomllib; project virtual environment works.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added separate Re2000 fresh-process sigma-0.3 magnitude CMA TOML, solver input and README for review. Verified inputs, actor/scales and inherited settings without preparing or launching training. Related tests: 101 passed; one unrelated existing Re550 collection-length expectation failed.
<!-- SECTION:FINAL_SUMMARY:END -->
