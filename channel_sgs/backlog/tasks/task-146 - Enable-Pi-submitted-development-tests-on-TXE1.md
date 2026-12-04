---
id: TASK-146
title: Enable Pi-submitted development tests on TXE1
status: To Do
assignee: []
created_date: '2026-12-02 05:35'
updated_date: '2026-12-02 06:06'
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
- [ ] #2 The standard job treats the live agent checkout as input and puts temporary fixtures, caches and executables in job-private scratch. Uncommitted edits may be tested, but Pi waits from submission through job completion before changing the checkout or test environment. The report under channel_sgs-results/dev/<job-id>/ records the job ID, test selection, checkout SHA, whether there were uncommitted changes, exit status and pytest results.
- [ ] #3 Implement and explicitly load a trusted, independent, read-only Pi reviewer in the box. Before submission and whenever the command or reviewed inputs change, it checks the command, changed code, fixtures, conftest and subprocesses for out-of-scratch writes, production paths, solver launches and nested submissions; unclear destinations are escalated before submission.
- [ ] #4 Boxed Pi submits a focused CPU smoke test from a clean checkout and reads the report at /results without user submission. Confirm the batch job uses host-valid paths and does not inherit model credentials or use /results as a write path.
<!-- AC:END -->
