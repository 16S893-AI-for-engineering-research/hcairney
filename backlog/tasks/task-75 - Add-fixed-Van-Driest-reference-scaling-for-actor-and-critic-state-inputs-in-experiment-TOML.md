---
id: TASK-75
title: >-
  Add fixed Van Driest reference scaling for actor and critic state inputs in
  experiment TOML
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-17 02:01'
updated_date: '2026-10-17 02:38'
labels: []
dependencies: []
references:
  - TASK-43
  - TASK-73
documentation:
  - docs/task-43/report.md
  - docs/task-43/range.json
type: feature
ordinal: 74000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
State actors currently consume z=log1p(chi), where chi=abs(U_y)*y^2/nu. Provide an optional fixed scale so these inputs have a useful nominal [-1,1] range without introducing state-dependent normalization or clipping. Reuse the retained TASK-43 converged Re550 N64 Van Driest reference, originating from TASK-22, and its full-precision observed maximum. Define z_ref=max_reference_cells(log1p(chi)) and x=2*z/z_ref-1. Zero maps to -1, not the smallest sampled cell value. The approximate published maximum 6.263 is descriptive only and must not be copied as the exact scale. Values above the reference maximum remain allowed above +1.

Expose this choice in experiment .toml configuration independently for actor and critic, preferably extending existing input_scaling vocabulary. Mixed state/coordinate critics need explicit independent column behavior; physical action inputs are unchanged. Preserve existing defaults and unscaled workflows. The scale is frozen once from the reference, never recalculated from a solver state, batch, replay group or new mesh.

Authorization: task creation and the requested planning only. No source edits, implementation, experiments or RL launches are authorized. Obtain implementation approval before beginning work. The recorded plan is a proposal to revalidate against current code on pickup.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Experiment TOML independently enables or disables fixed state scaling for actor and critic; resolved configuration records the exact value, transform and reference identity, and malformed or unsupported combinations fail clearly.
- [ ] #2 The reference is the retained TASK-43 Re550 N64 converged Van Driest case; full-precision z_ref is reproducibly derived and positive/finite. Mapping is x=2*log1p(chi)/z_ref-1 with physical zero mapped to -1 and the reference maximum to +1.
- [ ] #3 Finite values exceeding the reference maximum are accepted without clipping or adaptive rescaling; invalid scales and nonfinite observations fail explicitly.
- [ ] #4 Actor and critic state columns use identical results when identically configured across callbacks, equilibrium observations, replay/training and evaluation; mixed critics retain independently specified coordinate handling and unchanged physical action inputs.
- [ ] #5 Observation metadata, actor exports, checkpoints and resume compatibility preserve the exact transform and fixed reference; incompatible state scales cannot be silently loaded or reused with stored observations.
- [ ] #6 Existing unscaled state runs, coordinate-only scaling and production defaults remain unchanged; historical artifacts are not rewritten.
- [ ] #7 Focused automated tests cover mapping endpoints, excursions, invalid data/configuration, independent role/column settings, callback/training parity and save/load/resume compatibility; relevant regressions pass.
- [ ] #8 Feature/configuration documentation and affected decision contracts explain fixed optional scaling, reference provenance, permitted excursions, TOML usage and compatibility limits without claiming physical validation.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Retain exact reference provenance and a reproducible full-precision scale check, plus representative resolved TOML configurations.
- [ ] #2 Record test commands/results and review the change for consistent observation handling and unchanged defaults; explicitly report any unrun checks.
- [ ] #3 Publish a concise handoff specifying the state-input metadata required by subsequent pretraining and RL initialization.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Freeze TASK-43 van_driest z_ref=6.262665028195739 with artifact/input hashes; verify against retained values and current C++ builder without solving.
2. Test-first add input_scaling="van_driest_reference" for chi roles, independently; mixed critics additionally accept coordinate_input_scaling="none" or "minus_one_one". Keep minus_one_one coordinate-only and all existing defaults.
3. Extend existing strict observation definitions with optional exact state_scaling and mixed coordinate_scaling metadata, retaining schema identities and shared callback/equilibrium builders; existing metadata equality enforces persistence/replay compatibility.
4. Test endpoints/excursions/errors, independent mixed settings, callbacks, exports and resume incompatibility; run relevant regressions.
5. Document reference reproduction, TOML examples, decisions and pretraining handoff; report unrun checks.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User explicitly approved implementation in this conversation; historical planning-only restriction is superseded. No experiments or RL launches.

Implemented exact fixed reference metadata and shared post-log1p mapping; TOML input_scaling=van_driest_reference per chi role and independent mixed-critic coordinate_input_scaling=none|minus_one_one. Existing schema identifiers retained with strict optional metadata, so full-definition model/record/replay/checkpoint checks preserve compatibility without changes to persistence code. Added read-only reference checker and configuration/decision/feature documentation plus complete example. Initial red: missing state_scaling module; subsequent focused mapping/path checks pass. Baseline coordinate suite first had 14 environment failures from missing thread-limit variables; corrected environment passes. Broad first regression: 586 passed, 2 test-fixture failures (critic TOML replacement missed coordinate line), corrected; no production compatibility bypass. Final regression pending; no experiments launched.
<!-- SECTION:NOTES:END -->
