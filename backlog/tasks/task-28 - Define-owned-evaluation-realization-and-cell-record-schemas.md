---
id: TASK-28
title: 'Define owned evaluation, realization and cell record schemas'
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-4
dependencies:
  - TASK-25
  - TASK-26
references:
  - implementation_guide.md
ordinal: 28000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4; 6.7–6.8.

Transient states and incomplete evaluations must never masquerade as terminal replay.

Open decisions / blockers: Artifact serialization format and atomic-publication details require an explicit schema decision; these do not change complete-group admission semantics.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Versioned records identify behavior/base versions, case/mesh/target, transforms, action mapping, raw/executed/base actions and convergence/attempt provenance.
- [ ] #2 Immutable finalized records own arrays and distinguish completed-valid, failed and interrupted outcomes; invalid profiles are not equilibrium cell records.
- [ ] #3 Append-only attempt manifests and linked array hashes preserve failures and counters; persisted completion publishes only after artifacts validate.
<!-- AC:END -->
