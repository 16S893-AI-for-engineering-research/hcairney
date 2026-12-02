---
id: TASK-148
title: Submit approved incremental native builds and CharLES relinks
status: To Do
assignee: []
created_date: '2026-12-02 05:36'
labels:
  - development-workflow
dependencies:
  - TASK-145
references:
  - docs/build-charles.md
documentation:
  - docs/implement_development_workflow.md
type: task
ordinal: 144000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a user-run host command to build exactly a reviewed Git commit from the agent clone, without exposing the persistent build checkout to login-node Pi or touching production runs. Native test targets and the solver can be requested separately.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The host command fetches and pins the approved commit SHA, then submits a build-only debug-gpu job with no GPU request; a moving agent branch or uncommitted edits cannot change the build input.
- [ ] #2 One job at a time updates and builds channel_sgs-build; ordinary source changes reuse its build directories, and header/toolchain changes follow the documented clean-rebuild rules.
- [ ] #3 A successful job publishes a build ID with the source SHA, job ID, toolchain/profile and hashes of saved copies of the requested solver and/or native test executables; later rebuilds do not overwrite them.
- [ ] #4 Demonstrate an incremental rebuild while retaining the earlier build’s saved artifacts; publish logs under channel_sgs-results/build/<job-id>/ without running CharLES or modifying production.
<!-- AC:END -->
