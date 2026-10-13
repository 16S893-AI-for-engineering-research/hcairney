---
id: TASK-63
title: Use readable numbered resume segments
status: In Progress
assignee:
  - '@codex'
created_date: '2026-10-13 06:05'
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
- [ ] #1 New resumes use segment-0001, segment-0002 and subsequent numbers within each run, without overwriting existing paths.
- [ ] #2 Existing UUID segments remain intact and usable; gaps, interrupted folders and numbering beyond 9999 are handled safely.
- [ ] #3 Relevant tests and checkpoint documentation describe and verify numbered segments.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Allocate the next numbered segment by scanning existing numeric names and exclusively creating its folder, retrying occupied names. 2. Extend resume and allocation tests for repeated resumes, legacy folders, gaps, collisions and larger numbers. 3. Update the checkpoint guide and decision record, run focused regressions and record results.
<!-- SECTION:PLAN:END -->
