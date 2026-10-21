---
id: TASK-88
title: >-
  Skip tests with absent retained study inputs while preserving strict
  validation
status: Done
assignee:
  - '@coding-assistant'
created_date: '2026-10-21 00:00'
updated_date: '2026-10-21 00:33'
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
- [x] #1 Tests with declared absent retained inputs skip with actionable paths by default; strict mode fails instead.
- [x] #2 Present invalid inputs, unexpected missing outputs, and deliberate missing-input checks remain failures or ordinary tests rather than skips.
- [x] #3 Regression tests cover skip, strict, present, corrupt, and undeclared-input behavior; document normal and strict commands.
- [x] #4 Rerun the saved 361 unsuccessful tests and full Python suite; record outcomes and limitations.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add explicit per-test retained-input declarations and a pytest preflight with default skips and --require-retained-inputs strict failures.
2. Test the preflight in isolated pytest subprocesses, keeping corrupt files and unexpected missing outputs visible.
3. Declare dependencies for the audited tests without blanket module skips or exception interception; preserve deliberate missing-input tests.
4. Document usage and rerun the 361-test set plus the full Python suite.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added explicit per-test retained-input markers and an early pytest preflight. First regression run: all original 361 unsuccessful tests skipped. Initial full suite: 1119 passed, 391 skipped, one existing CUDA-driver warning; narrowing mixed parameterized validation cases to retain the prior passing coverage.

Final verification in channel-rans-dev, Release extension, matching TASK25_RUN_SOLVER and all three thread variables set to 1: full Python suite 1149 passed, 367 skipped, 1 existing CUDA-driver warning in 749.93s. All 1135 prior passing tests remain active; 14 new isolated pytest policy tests pass. Original 361 unsuccessful node IDs: 361 skipped by default; strict audit: 361 setup errors and zero skips. Mixed TOML/sweep validation parameters are individually marked to preserve 24 previously passing cases. git diff --check clean. No solver/training source changes or retained input restoration. Skipped study behavior remains unverified without retained data; concrete declarations are not recursive discovery of every historical dependency.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added per-test retained-input declarations, early missing-input skips, and --require-retained-inputs strict mode. Real code exceptions and deliberately missing/corrupt input tests are not intercepted. Added 14 policy regression tests and docs/testing.md. Verified full suite: 1149 passed, 367 skipped, no failures/errors; strict audit rejects all 361 missing-data cases.
<!-- SECTION:FINAL_SUMMARY:END -->
