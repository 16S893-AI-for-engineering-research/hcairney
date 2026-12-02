---
id: TASK-149
title: Submit reviewed native GPU and real solver verification against a saved build
status: To Do
assignee: []
created_date: '2026-12-02 05:36'
labels:
  - development-workflow
dependencies:
  - TASK-148
references:
  - scripts/test-task128-native.sh
  - scripts/slurm-task128-solver.sh
documentation:
  - docs/implement_development_workflow.md
type: task
ordinal: 145000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a user-run host verification command and a Pi skill and read-only reviewer to prepare feature-specific requests. Keep native GPU pytest checks separate from actual CharLES runs, and prove the handoff with one example of each. Do not migrate historical scripts or the existing opt-in direct-force pytest module.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A standard request identifies a saved build, verification kind, reviewed check and inputs, expected evidence and resource limits. The reviewer flags checks that could pass without exercising the feature and cannot approve or submit a job.
- [ ] #2 The host command binds the approved request to saved executable hashes and the reviewed test or case inputs before launching on an allocated GPU; a queued job does not use the mutable build checkout’s executable.
- [ ] #3 One native GPU pytest example runs against saved test executables without launching CharLES; a requested test that skips is reported as not run.
- [ ] #4 One separately approved bounded real solver example runs outside pytest, uses fresh output paths and no automatic retries, and reports solver completion separately from the feature check under channel_sgs-results/verify/<job-id>/.
<!-- AC:END -->
