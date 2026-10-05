---
id: TASK-26
title: Add strict experiment configuration and inference schemas
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-4
dependencies:
  - TASK-3
  - TASK-23
references:
  - implementation_guide.md
ordinal: 26000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 5.1; 6.1; 6.7.

Future critic variants must not overload actor inputs or hide settings in code defaults.

Open decisions / blockers: D8 coordinate transforms/scales await measured ranges; D15 unset learner values must stay explicit rather than being silently filled from the proposed network.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Experiment schema covers target, observations, action map, reward, evaluation, exploration, replay, learner, checkpoint and independent seeds with versioned IDs.
- [ ] #2 Actor and critic coordinate builders are distinct; fixed transforms are serializable and target/error/reference-coefficient leakage is tested absent.
- [ ] #3 Unsupported modes, unresolved required choices and inconsistent schema/case hashes are rejected; dry-run reports resolved settings.
<!-- AC:END -->
