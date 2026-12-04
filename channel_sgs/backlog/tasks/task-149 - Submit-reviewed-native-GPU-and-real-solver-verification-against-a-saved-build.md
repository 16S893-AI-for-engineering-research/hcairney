---
id: TASK-149
title: Submit reviewed native GPU and real solver verification against a saved build
status: To Do
assignee: []
created_date: '2026-12-02 05:36'
updated_date: '2026-12-02 06:06'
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
- [ ] #2 The user invokes a reviewed revision of the host command and batch script. Before queuing, the command pins the approved request and its reviewed code, checker and input hashes using the authoritative receipt stored with the saved executables. At job start it rejects mismatches before execution, uses staged or stable inputs, and does not fall back to the live agent or build checkout.
- [ ] #3 One native GPU pytest example runs on an allocated GPU against saved test executables without launching CharLES. Record the exact inputs and evidence that the feature ran; a requested test that skips is reported as not run.
- [ ] #4 One separately approved bounded real solver example runs on an allocated GPU outside pytest, uses fresh output paths and no automatic retries, and reports the exact inputs and solver completion separately from feature-check evidence under channel_sgs-results/verify/<job-id>/.
<!-- AC:END -->
