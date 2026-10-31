---
id: TASK-027
title: Implement restart validation and interrupted-episode recovery
status: To Do
assignee: []
created_date: '2026-10-24 22:16'
updated_date: '2026-10-31 18:53'
labels:
  - stage-6
milestone: m-5
dependencies:
  - TASK-026
references:
  - implementation_plan.md
type: task
ordinal: 27000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M6.2. Source: implementation_plan.md §8 Stage 6, and §8 Stage 6.

Recovery must preserve flow/learner association and never admit partial data. Own supported boundary restore and explicit interruption policy. Default incomplete-episode behavior is discard unless matching flow/accumulator restoration is deliberately supported.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Restore validates all configuration/artifact identities and the matching solver restart before resuming a supported boundary.
- [ ] #2 Interrupted/incomplete episode rows are discarded or restored only with matching validated flow/accumulator state; no partial admission or duplicate update occurs.
- [ ] #3 Bounded interruption/restart tests verify RNG continuation, counters, replay and optimizer state, with explicit numerical reproducibility tolerances.
- [ ] #4 Supported restart guarantees, limits, failure messages and extended recovery test commands are documented.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @openai
created: 2026-10-31 18:53
---
TASK-026 handoff: capture implemented/CPU verified; see docs/checkpoint-solver-audit.md and docs/checkpoints.md. Saved position is post-collection-pre-pressure-filter-tail-v1: old-policy first RHS is already prepared; volume pressure average is companion-only; wall histories are in flow.sles but startup RHS rebuild updates them again. Restore must allocate then reload matching histories/prepared arrays, restore PI effective force without a new update, execute the pending captured-step tail once, then activate the saved pending policy at next_tracking_index. Use a fresh sibling execution segment and fresh sockets/deadlines; preserve run identity, replay order/RNG, optimizers, completed transaction history and original endpoint; completed-run extension unsupported. No production resume CLI or solver equivalence is implemented. Final CPU1433 pass/182 optional skips, local binary compiles; GPU/CFD was NOT executed. Proposed separately approved baseline16 + interrupted8 + restored8-step comparison, prerequisites/budgets/commands are documented. This comment does not start TASK-027 or authorize solver runs.
---
<!-- COMMENTS:END -->
