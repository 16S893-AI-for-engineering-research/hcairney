---
id: TASK-001
title: Establish local project boundaries and strict run configuration
status: To Do
assignee: []
created_date: '2026-10-24 22:12'
labels:
  - stage-1
  - contracts
milestone: m-0
dependencies: []
references:
  - implementation_plan.md
type: task
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.1. Establish a self-contained foundation so later components cannot accidentally depend on the RANS or smarties implementations. Source: implementation_plan.md §§1, 7, 8 Stage 1, 9. Scope: local package/build/test entry points, declared dependencies, external CharLES adapter interface, strict versioned run configuration and inspection/dry-run. Excludes model implementation and solver integration. Later tasks own component-specific validation; do not invent their unresolved numerical settings.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Local build/test entry points and declared third-party/CharLES requirements are documented; project-owned code stays under channel_sgs and does not import, compile, link or load reference-project files.
- [ ] #2 Configuration rejects unknown fields, unsupported initial capabilities and invalid basic values; component-specific validation has an explicit extension contract.
- [ ] #3 Inspection/dry-run reports resolved configuration and identities without advancing CFD, drawing exploration noise or updating models.
- [ ] #4 Bounded tests exercise invalid configuration and dry-run side effects; independence from reference directories is checked without modifying those directories.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact test commands/results and resolved contracts for a fresh-context successor; distinguish implemented, small-test verified, long-run verified and blocked checks.
- [ ] #2 Document any longer-run handoff with validated configuration, launch/resume commands, resources/budget, expected artifacts and success/failure checks; expensive runs require explicit approval.
<!-- DOD:END -->
