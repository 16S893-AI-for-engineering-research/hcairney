---
id: TASK-88
title: >-
  Skip tests with absent retained study inputs while preserving strict
  validation
status: In Progress
assignee:
  - '@coding-assistant'
created_date: '2026-10-21 00:00'
updated_date: '2026-10-21 00:00'
labels: []
dependencies: []
type: bug
ordinal: 87000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Fresh git worktrees omit ignored study inputs. All 361 unsuccessful M8 tests stop on missing retained data, obscuring useful development checks. Make optional historical dependencies explicit without hiding corrupt inputs or deliberate missing-input tests.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Tests with declared absent retained inputs skip with actionable paths by default; strict mode fails instead.
- [ ] #2 Present invalid inputs, unexpected missing outputs, and deliberate missing-input checks remain failures or ordinary tests rather than skips.
- [ ] #3 Regression tests cover skip, strict, present, corrupt, and undeclared-input behavior; document normal and strict commands.
- [ ] #4 Rerun the saved 361 unsuccessful tests and full Python suite; record outcomes and limitations.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add explicit per-test retained-input declarations and a pytest preflight with default skips and --require-retained-inputs strict failures.
2. Test the preflight in isolated pytest subprocesses, keeping corrupt files and unexpected missing outputs visible.
3. Declare dependencies for the audited tests without blanket module skips or exception interception; preserve deliberate missing-input tests.
4. Document usage and rerun the 361-test set plus the full Python suite.
<!-- SECTION:PLAN:END -->
