---
id: DRAFT-2
title: Design multi-case replay and transfer evaluation contracts
status: Draft
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - deferred
  - decision
milestone: m-9
dependencies:
  - TASK-58
references:
  - implementation_guide.md
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.3 D12; 1.4; 7 Phase 9 later studies.

Single-case fitting provides no evidence of Reynolds or mesh transfer.

Open decisions / blockers: D12 multi-case distributions, cases, weights, critic context and transfer thresholds are unresolved; no automatic addition of global actor scales.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Case selection, case/evaluation/cell mass, actor-local restrictions and critic Reynolds context are explicitly specified.
- [ ] #2 Target projection and common metrics on held-out Re/meshes/initial guesses have independent validation and selection/test separation.
- [ ] #3 Feature/schema changes, replay compatibility and any weight transfer/optimizer reset are explicit new-experiment decisions.
<!-- AC:END -->
