---
id: TASK-75
title: >-
  Add fixed Van Driest reference scaling for actor and critic state inputs in
  experiment TOML
status: Done
assignee:
  - '@pi'
created_date: '2026-10-17 02:01'
updated_date: '2026-10-17 02:41'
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
- [x] #1 Experiment TOML independently enables or disables fixed state scaling for actor and critic; resolved configuration records the exact value, transform and reference identity, and malformed or unsupported combinations fail clearly.
- [x] #2 The reference is the retained TASK-43 Re550 N64 converged Van Driest case; full-precision z_ref is reproducibly derived and positive/finite. Mapping is x=2*log1p(chi)/z_ref-1 with physical zero mapped to -1 and the reference maximum to +1.
- [x] #3 Finite values exceeding the reference maximum are accepted without clipping or adaptive rescaling; invalid scales and nonfinite observations fail explicitly.
- [x] #4 Actor and critic state columns use identical results when identically configured across callbacks, equilibrium observations, replay/training and evaluation; mixed critics retain independently specified coordinate handling and unchanged physical action inputs.
- [x] #5 Observation metadata, actor exports, checkpoints and resume compatibility preserve the exact transform and fixed reference; incompatible state scales cannot be silently loaded or reused with stored observations.
- [x] #6 Existing unscaled state runs, coordinate-only scaling and production defaults remain unchanged; historical artifacts are not rewritten.
- [x] #7 Focused automated tests cover mapping endpoints, excursions, invalid data/configuration, independent role/column settings, callback/training parity and save/load/resume compatibility; relevant regressions pass.
- [x] #8 Feature/configuration documentation and affected decision contracts explain fixed optional scaling, reference provenance, permitted excursions, TOML usage and compatibility limits without claiming physical validation.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Retain exact reference provenance and a reproducible full-precision scale check, plus representative resolved TOML configurations.
- [x] #2 Record test commands/results and review the change for consistent observation handling and unchanged defaults; explicitly report any unrun checks.
- [x] #3 Publish a concise handoff specifying the state-input metadata required by subsequent pretraining and RL initialization.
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

Final verification (software checks, not physical validation):
Environment for pytest and inspection: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 PYTHONPATH=python TASK25_RUN_SOLVER="$PWD/build/python/cp311-cp311-linux_x86_64/Release/run_solver"; Python=/home/hcairney/miniforge3/envs/channel-rans-dev/bin/python.
Main command: $Python -m pytest tests/python/test_state_scaling.py tests/python/test_state_scaling_paths.py tests/python/test_input_scaling.py tests/python/test_state_features.py tests/python/test_state_training.py tests/python/test_flow_callback.py tests/python/test_toml_training.py tests/python/test_experiment.py tests/python/test_models.py tests/python/test_records.py tests/python/test_replay.py tests/python/test_learner.py tests/python/test_snapshots.py tests/python/test_checkpoint.py tests/python/test_initial_actor.py -q => 596 passed in 124.00s.
Additional command: $Python -m pytest tests/python/test_selection.py tests/python/test_record_storage_failures.py tests/python/test_actor_pretrain.py tests/python/test_task71_stage2.py -q =>110 passed in23.13s. An initial additional-suite invocation named a nonexistent test_initialization.py, collected no tests, and was corrected to the command above. Only warning: existing CUDA-driver warning; computations are CPU float64.
Reference: PYTHONPATH=python $Python scripts/check_task75_reference.py =>passes original artifact/input hashes and C++ rebuild at roundoff, prints frozen/rebuilt full-precision z_ref. Inspection: $Python -m channel_rans.train --config configs/state_reference_scaling.toml --inspect-json =>passes and creates no run directory. Representative resolved example, reference check and passing logs retained under runs/task-75/development/{task75-resolved.json,task75-reference.json,task75-regressions.log,task75-additional.log}. git diff --check passes.
Acceptance evidence: endpoint/excursion/nonfinite tests; full-precision reference and source hashes; 16 independent role/mixed-column combinations; altered scale/transform/reference/unsupported settings rejected; actual nonconstant callbacks and accepted-flow/replay/learner parity; physical C unchanged; model-pair and frozen actor export reload parity; relabelled stored observations rejected; exact 2-to-3 boundary continuation in full/checkpoint-only modes and incompatible actor/critic/coordinate scale resume rejection. Legacy defaults and coordinate/TASK-71/state workflows pass.
Reviewed final diff: three production Python files only, plus tests, new example/checker and feature/decision documentation. No historical evidence/configuration rewritten. C++/no-Python builds, full repository suite and GPU/cluster checks not rerun (no C++ changes); no experiments or RL campaigns launched.
TASK-76 handoff: preserve complete actor observation definition including state_scaling={input_scaling,transform,z_ref,reference:{artifact,case,identity,sha256}}, base chi/reconstruction/transforms plus architecture/action/provenance. Mixed critic coordinate_scaling is separate. Training rows are already transformed; never apply twice or infer from shape/rounded limits. Current initial_weights remains TASK-72 coordinate-only; state pretraining/transfer is TASK-76, not this change. See docs/state-reference-scaling.md.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented optional independent actor/critic fixed Van Driest state scaling, exact z_ref=6.262665028195739, with separate mixed-critic coordinate handling. Complete reference metadata flows through existing observation/export/replay/checkpoint contracts and incompatible reuse is rejected; defaults and historical artifacts remain unchanged. Added read-only reference reproduction, complete TOML example, documentation and TASK-76 handoff. Verified 706 passing automated checks, exact resume/reload parity, reference hashes/rebuild and no-work inspection; git diff --check clean. No experimental campaigns or physical-validation claim.
<!-- SECTION:FINAL_SUMMARY:END -->
