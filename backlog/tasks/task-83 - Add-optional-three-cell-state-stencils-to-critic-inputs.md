---
id: TASK-83
title: Add optional three-cell state stencils to critic inputs
status: Done
assignee:
  - '@coding-agent'
created_date: '2026-10-19 02:14'
updated_date: '2026-10-19 02:28'
labels: []
dependencies: []
references:
  - python/channel_rans/training_config.py
  - python/channel_rans/experiment.py
  - python/channel_rans/stencils.py
  - python/channel_rans/state_scaling.py
  - python/channel_rans/models.py
  - tests/python/test_state_scaling_paths.py
  - tests/python/test_stencil_pretrain.py
  - docs/state-reference-scaling.md
  - docs/training-toml.md
  - configs/task78-stencil-actor.toml
type: feature
ordinal: 82000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The actor already supports an ordered three-cell state stencil, while the critic accepts only scalar state observations. The user wants the critic to have the same optional state context without tying its selection or scaling to the actor. Existing independent scaling already works and must be preserved, not redesigned.

Agreed decisions: use critic.stencil = "scalar" | "three_cell", default scalar; three_cell requires chi and input_scaling = "van_driest_reference" for both actor and critic. Only state receives neighbour values; coordinates stay local to the current cell and physical action C remains unchanged. Keep the existing supported coordinate combinations; no new coordinate stencil or action scaling. State without scaling need not be removed, but unscaled stencils remain unsupported.

Current code inspection: training_config.py accepts stencil only for actor; ActorCoordinates builds scaled chi followed by ordered_stencil; CriticCoordinates supports scalar chi and optional local coordinates with independent state/coordinate scaling. LocalCritic concatenates observations with unchanged physical C. Existing scaling choices are none/minus_one_one for coordinates and none/van_driest_reference for chi, with coordinate_input_scaling controlling coordinates in a mixed critic.

Status reflects researched planning only. This request authorizes task creation and planning, not source edits, training, solver studies, or historical artifact changes. Obtain implementation authorization before source work.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Critic TOML accepts stencil = "scalar" or "three_cell"; omission preserves scalar behavior, and actor and critic stencil selections are independent.
- [x] #2 A three-cell critic stencil requires chi and input_scaling = "van_driest_reference"; unsupported stencil names, coordinate-only stencil requests, and unscaled stencil requests are rejected with clear errors. The actor retains its existing scaling requirement.
- [x] #3 Critic supports action plus coordinates only, scalar/stencil state only, or scalar/stencil state plus the currently supported local coordinate. Existing supported coordinate combinations are not expanded.
- [x] #4 Three-cell critic state inputs match the shared actor rule: adjacent left/current/right scaled chi, with current-cell substitution for missing neighbours. Mixed observation order is chi_left, chi, chi_right, then the selected current-cell coordinate; unchanged physical C is appended last by LocalCritic.
- [x] #5 Actor and critic scaling remain independently configurable. State uses the existing fixed Van Driest reference, y_plus uses its existing log1p/physical-endpoint mapping, and y_over_h uses its existing identity/physical-endpoint mapping. Mixed critic coordinate_input_scaling remains independent of state scaling; physical C is never rescaled.
- [x] #6 Collection, learning, evaluation, replay, and model/checkpoint reconstruction support the declared critic stencil width and ordered inputs. Exact reload/resume accepts matching contracts and rejects incompatible scalar/stencil or scaling contracts.
- [x] #7 Existing scalar configurations and saved artifacts remain readable with unchanged behavior; existing actor stencil behavior is unchanged.
- [x] #8 Documentation and a TOML example explain independent actor/critic stencil selection, required state scaling, mixed-input coordinate scaling, ordering, and boundary behavior.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Add focused tests for valid and invalid TOML settings, independent role selections, state/coordinate/action scaling, exact stencil ordering, and both boundaries.
- [x] #2 Run bounded integration tests for stencil collection/replay/learning and reload/resume compatibility, plus relevant existing actor stencil and scaling regressions; record commands and results in this task.
- [x] #3 Review changed interfaces for observation-width assumptions and contract compatibility; record any intentional compatibility decisions before implementation.
- [x] #4 Update user-facing configuration documentation/examples without modifying historical study artifacts or launching training/solver experiments; tests establish software behavior, not physical validity.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. After implementation authorization, re-read this task and inspect current configuration, observation builders, shared stencil rules, model widths, replay/records, evaluation, and checkpoint/resume validation. Confirm no intervening changes alter the agreed contract.
2. Add failing focused tests for critic stencil configuration, validation, independent actor/critic selection, and exact scaled state/local-coordinate/action ordering, including boundary substitution.
3. Extend critic configuration and observation metadata/building using the existing shared ordered stencil and fixed state scaling. Preserve scalar defaults, local coordinate mappings, unchanged action, and actor behavior.
4. Audit downstream observation-width and schema assumptions; update collection, records/replay, model loading, evaluation, and resume checks only where needed. Preserve legacy scalar identities and reject mismatched stencil contracts.
5. Add bounded integration and compatibility tests covering state-only and mixed stencil critics, actor scalar/stencil independence, learning, replay, model reload, and exact resume.
6. Update TOML documentation and a current example. Run focused tests and relevant regressions, then record evidence, limitations, and any follow-up work before completion. Do not launch scientific studies or alter retained artifacts.

7. Implement against current interfaces with tests first; preserve scalar authored defaults and serialized identities, use shared ordered_stencil through ActorCoordinates for critic state, and adjust only state-only/mixed routing where expanded widths invalidate assumptions.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implementation authorized by user. Interface audit: model and learner widths and state-record shapes derive from feature_names; preserve existing scalar definitions by adding stencil metadata only when requested. Critic semantic features remain chi plus optional coordinate; expanded feature_names describe network columns. State-only routing must use semantic features rather than expanded width. Existing complete observation definitions drive model and resume compatibility; no schema version change planned.

Implemented optional critic stencil metadata and expanded network feature_names using the unchanged shared actor state/stencil builder. Fixed state-only/mixed routing to use declared semantic features, not expanded width. No downstream model/replay/checkpoint changes needed: widths derive from feature_names and compatibility compares complete definitions. Scalar omission and explicit scalar produce identical experiment definitions. Added configs/critic_stencil.toml and updated both configuration guides; no historical artifacts modified.
Test-first evidence: initial new resolution test failed as intended with critic unknown key stencil. Initial regression attempt without required thread environment failed at checkpoint environment guards; reran with the documented environment.
Verification command: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest -q tests/python/test_critic_stencil.py tests/python/test_state_scaling_paths.py tests/python/test_state_training.py tests/python/test_stencil_pretrain.py tests/python/test_stencil_coupled_assessment.py tests/python/test_toml_training.py tests/python/test_input_scaling.py tests/python/test_state_scaling.py tests/python/test_models.py tests/python/test_records.py tests/python/test_replay.py tests/python/test_checkpoint.py tests/python/test_experiment.py
Result: 600 passed in 133.21s. One existing PyTorch CUDA-driver warning; tests use CPU. New tests cover independent actor scalar/stencil selection, scaled/unscaled scalar actor with stencil critic, state-only and both mixed coordinates, coordinate scaling, both boundaries, exact network column/action ordering, invalid TOML/metadata, collection/replay/learning under both storage modes, nonconstant accepted-flow records, model round-trip, exact resumed-vs-continuous weights, and scalar/stencil/state/coordinate incompatibility rejection. Existing regressions cover legacy scalar artifacts, coordinate critics, actor stencils and scaling. git diff --check passed.
Only bounded software integration tests were run; no scientific training campaign or solver study was launched. Passing tests establishes software behavior, not physical validity.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added independently selectable three-cell critic state context with fixed state scaling, local independently scaled coordinates, and unchanged physical action. Preserved scalar defaults and existing serialized schemas; matching models/checkpoints reconstruct correctly and exact resume rejects changed contracts. Added focused tests, configuration documentation and a complete TOML example. Verified 600 tests passing plus git diff --check; no historical artifacts or scientific campaigns changed.
<!-- SECTION:FINAL_SUMMARY:END -->
