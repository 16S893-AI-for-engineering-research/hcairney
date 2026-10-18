---
id: TASK-80
title: Assess TASK-79 production starts with a doubled callback allowance
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-18 20:51'
updated_date: '2026-10-18 20:53'
labels: []
dependencies: []
references:
  - TASK-79
documentation:
  - runs/task-79/coupled-v1/report/report.md
ordinal: 79000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-79 production-start tanh and ReLU cases stopped at 100000 callbacks with velocity errors within the comparison limits but without steady convergence. User approves a separate follow-up and launch: “this sounds good, go ahead and record this requested follow-up in a new backlog task and launch the re-runs.” Restart exactly those two actors from the original production velocity with 200000 callbacks. Only the callback allowance changes; retain 600 seconds/case, 3600 seconds launch-through-report, 1 GiB storage, solver controls and independent convergence/velocity/coefficient gates. Preserve original evidence and use exclusive new output. No reference-start reruns, continuation from stopped states, tuning, refits, RL or additional attempts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Freeze identities and user authorization; exactly tanh and ReLU original production starts, 200000 callbacks, otherwise unchanged numerical controls and actors.
- [ ] #2 Bounded checks verify the two-case scope, unchanged controls, frozen input identities and approval refusal; historical TASK-79 evidence is unchanged.
- [ ] #3 Attempt each declared case once with original time/storage limits and pause/continue rules, monitor periodically and retain all outcomes and partial evidence without automatic reruns.
- [ ] #4 Report independent convergence, velocity and coefficient outcomes, component coverage, histories, profiles, budget accounting and descriptive comparison with the original production runs.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse TASK-79 worker/supervision and solver-free reporting in task-specific entry points without changing historical files. 2. Test scope and identity/approval gates with bounded inference only. 3. Freeze new commands and identities and record the explicit user launch authorization. 4. Launch exactly two original-production-start cases once, probe periodically, report and compare with TASK-79; leave outcome review to user.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Task-specific runner reuses unchanged TASK-79 worker and supervision; task-specific solver-free reporter compares the two new production states with retained original production states. 49 bounded tests passed in 6.00 s, compilation and git diff --check passed; no approval-free solves. Frozen docs/task-80/prelaunch.json SHA256 d11110f1c49e69d5458285486082337132354dc94a7b6fe0a7ef129597d572b1 binds exact starts, actors, sources, inputs, commands and all controls; includes hashes of all 211 historical TASK-79 files. User explicit implementation/launch instruction recorded in separate runs/task-80/approval-launch.json. Launching two cases only, no additional approval gate requested by user; retain 600 s/case, 3600 s total including reporting, 1 GiB across runs/task-80, no retries. Backlog remote refresh reports missing GitHub SSH credentials; local CLI task creation/update succeeded.
<!-- SECTION:NOTES:END -->
