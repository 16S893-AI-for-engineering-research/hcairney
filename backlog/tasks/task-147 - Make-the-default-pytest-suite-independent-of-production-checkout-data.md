---
id: TASK-147
title: Make the default pytest suite independent of production checkout data
status: To Do
assignee: []
created_date: '2026-12-02 05:35'
updated_date: '2026-12-02 06:06'
labels:
  - development-workflow
dependencies:
  - TASK-146
documentation:
  - docs/implement_development_workflow.md
type: task
ordinal: 143000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The fresh agent clone lacks ignored reference files, actor artifacts and historical run evidence that some default tests read. Separate ordinary regression tests from checks whose purpose is to inspect specific historical data. Do not mirror production data or weaken tests by blanket-skipping failures.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Run a clean-clone baseline on a compute node and identify failures caused by missing ignored inputs or assumptions about the checkout name or path.
- [ ] #2 Ordinary tests affected by those failures use tracked or generated fixtures and work from a fresh clone without copying or linking production runs, artifacts, meshes or reference data.
- [ ] #3 Historical checks that genuinely require external evidence opt in through explicit inputs; absent optional data is reported as not run, and an explicitly requested check with missing inputs cannot be reported as passing.
- [ ] #4 Document and install the dependencies needed by ordinary CPU tests, including NumPy, Torch and Matplotlib. A compute-node run of the default suite records the result and intentional skips; missing ordinary dependencies must not silently yield a passing baseline. Native GPU and real solver runs are not required by that suite.
<!-- AC:END -->
