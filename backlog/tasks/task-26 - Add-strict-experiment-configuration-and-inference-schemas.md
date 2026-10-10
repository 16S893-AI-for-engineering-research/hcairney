---
id: TASK-26
title: Add strict experiment configuration and inference schemas
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 21:36'
labels:
  - decision-needed
milestone: m-4
dependencies:
  - TASK-3
  - TASK-23
references:
  - implementation_guide.md
ordinal: 26000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 5.1; 6.1; 6.7.

Define the strict Python experiment configuration and coordinate inference contracts, without implementing training. Future critic variants must not overload actor inputs or hide settings in code defaults.

User-approved starting decisions: actor and critic independently select y_plus, y_over_h, or both. Apply log1p to the selected y_plus input; y_over_h is initially untransformed. The initial example selects log1p(y_plus) alone for both networks. Support explicitly incomplete configurations, but never treat them as runnable. Require separate explicit seeds for network initialization, parameter-space exploration and replay sampling.

D8: the initial transform is chosen; no additional scaling is implicit. Any proposed additional fixed scale needs measured-range evidence and user approval. D15: unset learner settings remain explicitly unresolved; production calibration belongs to later tasks.

Scope guard: update the guide and D8 to reflect the approved coordinate choices while preserving other contracts and this milestone gate. Action-map implementation and baseline initialization remain in TASK-27, record ownership in TASK-28, evaluation lifecycle in TASK-29, and networks/replay/learning/calibration in later tasks. Add focused tests; passing tests is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Experiment schema covers target, observations, action map, reward, evaluation, exploration, replay, learner, checkpoint and independent seeds with versioned IDs.
- [ ] #2 Actor and critic coordinate builders are distinct and independently support y_plus only, y_over_h only, or both with explicit feature ordering. Target velocities, target errors and reference coefficients are excluded from inference inputs and leakage tests verify this.
- [ ] #3 Unknown fields, unsupported versions or modes, invalid/nonfinite values, and inconsistent schema, case, mesh or target identities/hashes are rejected with clear errors, reusing existing identity rules where available.
- [ ] #4 Transforms and feature selections are versioned and serializable; save/load reproduces feature ordering and values. Selected y_plus uses log1p; y_over_h is initially untransformed. No running normalization or implicit additional scaling is introduced; additional fixed scaling requires measured-range evidence and approval.
- [ ] #5 Explicitly incomplete configurations can be loaded and inspected. Dry-run reports resolved settings, lists unresolved required choices and marks such configurations not runnable. Runnable validation rejects unresolved required choices without inserting proposed network or learner defaults; dry-run performs no solve, training or output-artifact creation.
- [ ] #6 Network initialization, parameter-space exploration and replay sampling have separate explicitly supplied seed fields; no hidden seed defaults or automatic master-seed derivation are used. Missing required seeds remain unresolved and prevent runnable validation.
- [ ] #7 An initial example explicitly selects log1p(y_plus) alone for both actor and critic and marks uncalibrated required learner settings unresolved. Schema documentation, implementation_guide.md Section 6.1 and DECISIONS.md D8 consistently describe the approved selectable inputs and revised starting example.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests pass for configuration validation, all actor/critic coordinate selections, transform save/load consistency, leakage prevention, identity mismatches, explicit seeds and incomplete-configuration/dry-run behaviour.
- [ ] #2 Relevant existing Python tests pass, and implementation notes record the commands and results; no claim of physical-model validation is made.
- [ ] #3 Schema reference and example configuration document supported fields, versions, feature ordering/transforms, seed roles, unresolved-value representation and the distinction between inspection and runnable validation.
- [ ] #4 implementation_guide.md and DECISIONS.md are reconciled with the approved decisions; no production learner settings are calibrated or silently adopted in this task.
- [ ] #5 Implementation notes record remaining unresolved choices and deferred work; the implementation plan matches the delivered scope and acceptance criteria are checked only against recorded verification evidence.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review existing numerical configuration, target/mesh identities, reward contracts, binding geometry and Python test conventions. Define the supported initial coordinate-only modes and reuse existing identity rules; do not implement downstream training components.
2. Define the versioned experiment schema, explicit unresolved-value representation, separate inspection versus runnable validation, feature ordering and named seed fields. Add focused tests for strict parsing, identity compatibility and unresolved-choice handling.
3. Implement configuration loading, serialization and validation for all required groups. Represent existing action/reward/evaluation contracts without implementing the action map, lifecycle or learner; reject unsupported choices and hidden defaults.
4. Add separate actor and critic coordinate builders with independent selection of y_plus, y_over_h or both. Implement log1p(y_plus) and initially untransformed y_over_h with versioned serializable definitions. Test all selections, mixed actor/critic choices, numerical values, save/load parity and exclusion of target/error/reference-coefficient inputs. Report measured coordinate ranges without using them to silently introduce scaling; seek approval if additional fixed scaling is proposed.
5. Add a dry-run entry point that reports resolved settings, identities, seed roles and unresolved choices, clearly distinguishing incomplete from runnable configurations. Test that it does not solve, train or create output artifacts and that runnable validation rejects incomplete settings.
6. Add the initial example using log1p(y_plus) alone for both networks with explicitly unresolved uncalibrated settings. Document the schema and dry-run usage; reconcile implementation_guide.md Section 6.1 and DECISIONS.md D8 with these decisions.
7. Run focused and relevant existing Python tests, record verification commands/results and outstanding downstream choices, then review every acceptance criterion and Definition of Done item against evidence. Keep action-map implementation, records, evaluation lifecycle and learner calibration in their existing tasks.
<!-- SECTION:PLAN:END -->

## Comments

<!-- COMMENTS:BEGIN -->
created: 2026-10-10 21:34
---
User-approved starting decisions from design discussion:
- Support coordinate input choices y_plus only, y_over_h only, or both; actor and critic select independently using distinct builders.
- Initial example uses log1p(y_plus) alone for both actor and critic. This changes the guide's current two-coordinate starting example; reconcile implementation_guide.md Section 6.1 and DECISIONS.md D8 during implementation. No automatic additional scaling; any proposed fixed scale requires measured-range evidence and approval.
- Support explicitly incomplete configurations. Dry-run reports unresolved choices and marks them not runnable; execution rejects missing required settings. Do not silently insert proposed learner defaults.
- Require separate explicit seeds for network initialization, parameter-space exploration, and replay sampling; forcing seeds belong to later forcing support.
This discussion records starting decisions only; implementation has not begun.
---
<!-- COMMENTS:END -->
