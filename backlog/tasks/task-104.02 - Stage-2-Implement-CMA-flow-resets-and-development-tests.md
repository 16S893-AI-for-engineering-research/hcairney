---
id: TASK-104.02
title: 'Stage 2: Implement CMA flow resets and development tests'
status: To Do
assignee: []
created_date: '2026-11-14 01:28'
labels: []
dependencies:
  - TASK-104.01
references:
  - src/channel_sgs/cma_controller.py
  - src/channel_sgs/cma_config.py
  - native/adapter/cma.cpp
  - native/include/channel_sgs/solver_cma.inc
  - docs/cma-configuration.md
  - docs/build-charles.md
  - docs/task074-stage3.md
parent_task_id: TASK-104
type: feature
ordinal: 102000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Implement the optional independent-rollout mode using the Stage 1 findings and any explicitly approved numerical corrections. Keep persistent workers, existing output directories, and increasing absolute solver step/time. Development testing, including CPU-only automated tests, must run exclusively in documented default_group/debug-gpu allocations. Follow project build guidance for any development compilation; full verification build and real solver execution belong to Stage 3. Do not add solver runs, fresh-launch equivalence requirements, or arbitrary candidate-sequence production settings.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An opt-in evaluation setting selects reset-each-rollout behaviour; continuous flow remains the default and existing configs remain compatible.
- [ ] #2 Every reset-mode assignment restores the effective worker restart flow, clears relevant previous-candidate solver/forcing/history/cache state, installs the assigned actor before actor-dependent rebuilding, and resets collection state before warmup; no reset occurs for idle workers or controller stop.
- [ ] #3 Absolute solver step/time, rollout identities, and total-work bookkeeping remain monotonic; restart clock values are not reapplied at rollout boundaries.
- [ ] #4 Each reset rollout receives initial_warmup_steps followed by collection_steps, with consistent assignment validation, NSTEPS budgets, and result checks; continuous-mode warmup/budget behaviour remains unchanged.
- [ ] #5 Worker-specific restart overrides remain supported; evaluation mode is recorded in campaign metadata and changes of mode on resume are rejected. Existing resume mechanics remain in use.
- [ ] #6 Current output directories and unique image output are preserved; force/probe streams remain coherent, candidate-crossing accumulated samples are cleared, and diagnostic schedules are preserved where possible with tested boundary semantics.
- [ ] #7 A test-only driver supplies fixed A, B, A actor weights with distinct assignment identities through the real worker assignment path, without changing production CMA sampling.
- [ ] #8 Development tests cover reset ordering and boundaries within/across generations, resume configuration and warmup, metadata compatibility, diagnostics, and continuous-mode paths including absence of reset calls; commands, allocation/job details, and results are retained from debug-gpu only.
- [ ] #9 Configuration and design documentation describe reset semantics, monotonic clocks, warmup, diagnostics, worker overrides, resume restrictions, and the distinction from exact fresh-launch equivalence.
- [ ] #10 Implementation honours the Stage 1 approval gate; shared numerical-behaviour changes or a concrete need for extra solver verification are returned for review before proceeding.
<!-- AC:END -->
