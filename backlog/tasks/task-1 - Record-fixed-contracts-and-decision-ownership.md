---
id: TASK-1
title: Record fixed contracts and decision ownership
status: In Progress
assignee:
  - '@1hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-05 22:11'
labels:
  - decision-needed
milestone: m-0
dependencies: []
references:
  - implementation_guide.md
  - DECISIONS.md
documentation:
  - DECISIONS.md
modified_files:
  - DECISIONS.md
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1–2; 1.3; 7.

Future numerical and learner components must share one interpretation of the guide rather than turning illustrative settings into agreement.

Open decisions / blockers: D1 dimensional case values and D2 verification cases are not selected; D2–D20 contain settings to be resolved in their owning tasks. Do not treat all rows as either wholly open or wholly agreed.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A versioned decision register covers D1–D20 with fixed contract, proposal, unresolved detail, evidence needed and blocking milestone distinguished.
- [ ] #2 Fixed positive G and derived units, physical-C actions, terminal-only learning, parameter exploration, sequential initial collection and pause-on-failure remain explicit invariants.
- [ ] #3 Guide ambiguities are documented: Section 6.8 governs initial failure handling (no penalty replay); proposed layout names are not external dependencies.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 A decision-register document is committed in version control and linked from TASK-1, with one complete, consistently structured entry for each of D1–D20.
- [ ] #2 Each entry identifies the fixed contract, current proposal, unresolved details, evidence required, owning backlog task(s), and the milestone or gate it blocks; unresolved values are not presented as agreed defaults.
- [ ] #3 The register has been checked against implementation_guide.md Sections 1–2, 6.8, and 7, and explicitly preserves the fixed invariants and failure-handling precedence named in the acceptance criteria.
- [ ] #4 Documentation references are valid, proposed layout names are clearly non-binding, and every open decision has an identifiable downstream owner or is explicitly flagged as an ownership gap.
- [ ] #5 All acceptance criteria are verified with reviewable documentation evidence; no test result is represented as physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Re-read the governing guide sections and inventory D1–D20, separating immutable contracts from proposals and genuinely unresolved values.
2. Inspect the backlog dependency graph and relevant downstream tasks to map each decision to an owning task and blocking milestone/gate; flag rather than guess any ownership gaps.
3. Add a versioned decision-register document with a consistent schema: ID/topic, fixed contract, proposal, unresolved detail, evidence needed, owner task(s), and blocking milestone/gate.
4. Populate all 20 entries, preserving positive-G/derived-unit, physical-C, terminal-learning, parameter-exploration, sequential-collection, and pause-on-failure invariants; make Section 6.8 precedence explicit.
5. Cross-link the register from TASK-1 and, if appropriate after review, from the implementation guide without turning proposed paths or names into dependencies.
6. Review the completed register against TASK-1 acceptance criteria and the guide, then record objective verification evidence before finalizing the task.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created DECISIONS.md register version 1 with one consistently structured entry for D1–D20. Each entry separates fixed contract, current proposal, unresolved detail, required evidence, owner task(s), and blocking milestone/gate. Explicitly recorded D20 and later optional work as ownership gaps rather than guessing owners.

Review checks: parsed exactly D1–D20 in sequence; verified all six fields in every entry; verified the implementation_guide.md link exists; git diff --check passes. The register explicitly preserves positive-G derived units, physical-C actions, terminal-only learning, per-evaluation parameter exploration, sequential collection, and Section 6.8 pause/exclusion precedence. Documentation checks are not represented as physical-model validation.
<!-- SECTION:NOTES:END -->
