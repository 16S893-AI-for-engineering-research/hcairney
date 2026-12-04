---
id: TASK-148
title: Submit approved incremental native builds and CharLES relinks
status: To Do
assignee: []
created_date: '2026-12-02 05:36'
updated_date: '2026-12-02 06:06'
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
- [ ] #1 The user runs the host submission command and batch script from a reviewed revision, not the live agent checkout. The host command fetches and pins the approved commit SHA before submitting a build-only debug-gpu job with no GPU request; a moving agent branch or uncommitted edits cannot change the build input.
- [ ] #2 Each job checks out its pinned SHA and has exclusive use of channel_sgs-build from checkout through saving executables. Ordinary source changes reuse its build directories, and header/toolchain changes follow the documented clean-rebuild rules.
- [ ] #3 A successful job saves the requested executables and authoritative receipt under a new build ID. The receipt records the source SHA, job ID, toolchain/profile and executable hashes; a copy is published with the results. Later builds do not overwrite either the saved executables or their receipt.
- [ ] #4 Demonstrate an incremental rebuild while retaining the earlier build’s saved artifacts; publish logs under channel_sgs-results/build/<job-id>/ without running CharLES or modifying production.
<!-- AC:END -->
