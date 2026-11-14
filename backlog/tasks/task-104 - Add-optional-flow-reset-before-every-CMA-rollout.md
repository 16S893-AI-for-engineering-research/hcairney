---
id: TASK-104
title: Add optional flow reset before every CMA rollout
status: To Do
assignee: []
created_date: '2026-11-14 01:28'
labels: []
dependencies: []
references:
  - docs/task027-pressure-history-gap.md
  - docs/implement_cma_training.md
  - docs/cma-configuration.md
  - docs/build-charles.md
  - docs/task074-stage3.md
type: feature
ordinal: 100000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA currently carries each worker flow continuously between candidates. Add an opt-in mode for independent candidate evaluations from the configured saved flow, without changing the training directory layout or rewinding solver step/time. Preserve continuous mode as the default. Deliver through three ordered stages: pressure-history investigation; implementation and development testing; build and bounded solver verification. Task creation does not authorize solver runs. All development and verification testing, including CPU-only automated tests, must run in Slurm default_group/debug-gpu allocations, not on the login node or another partition. Follow the referenced project environment, GPU allocation, build, and resource-budget guidance.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Three ordered stages are completed with retained findings, development test evidence, build identity, and approved bounded verification evidence.
- [ ] #2 Reset mode restores each effective worker flow_restart before every candidate rollout within and across generations, resets relevant solver history and collection state, and rebuilds actor-dependent fields using the assigned candidate; worker-specific restart overrides remain supported.
- [ ] #3 Solver step/time remain increasing and the existing training output layout is preserved; full initial_warmup_steps applies to every reset-mode rollout, with corresponding work budgets.
- [ ] #4 Continuous mode remains the default; mode metadata is retained and switching evaluation modes on campaign resume is rejected.
- [ ] #5 Pressure-history numerical changes require explicit approval; all development and verification testing uses debug-gpu, and solver runs require a separately agreed budget and explicit approval.
<!-- AC:END -->
