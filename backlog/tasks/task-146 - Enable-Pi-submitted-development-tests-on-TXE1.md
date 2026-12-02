---
id: TASK-146
title: Enable Pi-submitted development tests on TXE1
status: To Do
assignee: []
created_date: '2026-12-02 05:35'
labels:
  - development-workflow
dependencies:
  - TASK-145
documentation:
  - docs/implement_development_workflow.md
type: task
ordinal: 142000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Let Pi run and rerun development tests on demand from its login-node box. Use direct sbatch and a standard batch script, without a submission helper or compute-node sandbox. The development reviewer is an advisory safeguard, not a permissions boundary. This task needs only a focused smoke test, not a clean-clone full-suite pass.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Pi can submit a selected pytest run on debug-gpu using a standard CPU-only job with explicit resource and wall-time limits, no GPU request and no automatic requeue; pytest runs on the compute node, not on the login node.
- [ ] #2 The standard job treats the agent checkout as input, puts temporary fixtures, caches and executables in job-private scratch, and publishes the job ID, exit status and pytest results to channel_sgs-results/dev/<job-id>/.
- [ ] #3 A read-only Pi reviewer checks the proposed command, changed code, fixtures, conftest and subprocesses for out-of-scratch writes, production paths, solver launches and nested submissions; unclear destinations are escalated before submission.
- [ ] #4 Boxed Pi submits a focused CPU smoke test and reads its status and report at /results without the user submitting that test job.
<!-- AC:END -->
