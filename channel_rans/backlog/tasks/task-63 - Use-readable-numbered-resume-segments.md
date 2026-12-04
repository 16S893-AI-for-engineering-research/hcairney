---
id: TASK-63
title: Use readable numbered resume segments
status: Done
assignee:
  - '@codex'
created_date: '2026-10-13 06:05'
updated_date: '2026-10-13 06:08'
labels: []
dependencies: []
ordinal: 63000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Resume folders currently use random UUIDs, making runs harder to browse. The user requested sequential readable names while preserving previous and interrupted evidence.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 New resumes use segment-0001, segment-0002 and subsequent numbers within each run, without overwriting existing paths.
- [x] #2 Existing UUID segments remain intact and usable; gaps, interrupted folders and numbering beyond 9999 are handled safely.
- [x] #3 Relevant tests and checkpoint documentation describe and verify numbered segments.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Allocate the next numbered segment by scanning existing numeric names and exclusively creating its folder, retrying occupied names. 2. Extend resume and allocation tests for repeated resumes, legacy folders, gaps, collisions and larger numbers. 3. Update the checkpoint guide and decision record, run focused regressions and record results.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented next-number allocation with exclusive folder creation and collision retry. Existing UUID naming remains supported without renaming evidence; strict source/environment resume requirements remain unchanged. Updated the checkpoint guide and DECISIONS.md. Verification: 120 tests passed across test_checkpoint.py, test_training.py and test_training_failures.py (131.13 seconds), plus the added legacy UUID-to-numbered resume integration test passed separately (5.12 seconds). Tests cover repeated resumes and parent links, preserved evidence, gaps/interrupted folders, occupied-path retry and continuation beyond 9999. Existing CUDA driver warning only. Used the existing build/task34-check binding with refreshed Python sources and all required thread variables set to 1. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Resume output folders now use segment-0001, segment-0002 and subsequent numbers while preserving existing evidence and UUID-name support. Updated tests and checkpoint documentation; 121 relevant tests and git diff --check passed.
<!-- SECTION:FINAL_SUMMARY:END -->
