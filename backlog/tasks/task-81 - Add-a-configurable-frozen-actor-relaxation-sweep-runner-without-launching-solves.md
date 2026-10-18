---
id: TASK-81
title: >-
  Add a configurable frozen-actor relaxation sweep runner without launching
  solves
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-18 23:18'
labels: []
dependencies: []
ordinal: 80000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User requests a Python wrapper and configuration to compare velocity relaxation for the retained TASK-79/80 actors from the original C=kappa velocity. Implement only; no experimental launch. Preserve historical evidence.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Preview lists configured cases without solving or creating run outputs; six new cases use original starts and retained actor hashes.
- [ ] #2 Explicit launch runs isolated bounded cases with compatible iteration logs, results, no overwrite or rerun, and clear failure accounting.
- [ ] #3 Configuration and documentation cover launch, limits, baseline references and future growth settings; bounded tests run without experimental solves.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse frozen stencil loader and solver callback interface; add validated standalone JSON sweep config with pinned inputs. 2. Implement read-only preview and explicit serial subprocess launch with exclusive outputs, time/storage limits and JSONL evidence. 3. Add fake-solver/process tests and launch documentation; run bounded tests and preview only.
<!-- SECTION:PLAN:END -->
