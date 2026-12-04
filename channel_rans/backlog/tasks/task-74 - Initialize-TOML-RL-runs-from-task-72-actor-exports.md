---
id: TASK-74
title: Initialize TOML RL runs from task-72 actor exports
status: Done
assignee:
  - '@pi'
created_date: '2026-10-16 05:24'
updated_date: '2026-10-16 05:41'
labels: []
dependencies: []
references:
  - docs/task-72-results.md
modified_files:
  - python/channel_rans/initial_actor.py
  - python/channel_rans/train.py
  - python/channel_rans/training_config.py
  - tests/python/test_initial_actor.py
  - tests/python/test_input_scaling.py
  - docs/training-toml.md
ordinal: 73000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User approved optional actor.initial_weights with strict matching, equivalent old/new coordinate handling, fresh RL state and retained source identity. Implement and test only; no experimental RL launch.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Optional TOML actor path resolves relative to TOML; omitted setting preserves defaults; incompatible exports fail before run creation
- [x] #2 Task-72 tanh and ReLU weights preserve raw/applied predictions with equivalent scaling; critic, optimizers, replay, exploration and counters start fresh
- [x] #3 Run retains starting actor and hash; checkpoint resume restores trained state without external source and rejects changed identity
- [x] #4 Focused and relevant regression tests pass; usage and limitations documented; no experimental RL training
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Baseline existing TOML/export/checkpoint tests; add failing fixture for optional starting weights. 2. Resolve and validate task-72 source and equivalent input mapping; retain bytes/hash/provenance and transfer only weights into a fresh RL actor. 3. Preserve source identity in checkpoints and resume from retained copy, never reapply weights. 4. Test both activations, rejection cases, fresh state and exact real-solver bounded resume; document and run regressions.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented optional actor.initial_weights, strict task-72 loading/equivalent scaled-log mapping, exact-byte retention with source metadata/hash, fresh weight-only RL transfer and checkpoint-owned resume. Baseline 116 passed (80.13s); first red test rejected missing initial_weights as intended. Added red/green symlink-resume regression. Focused v4: 19 passed (6.27s), both activations and both evidence modes, actual bounded solver fixtures, exact resumed model/optimizer parity, fresh critic/replay/exploration/counters, RNG-safe inspection, invalid exports/configs, no-checkpoint retention. Existing CUDA-driver warning only. No experimental RL/pretraining launches; broader regressions pending.

Final verification: 502 passed in139.62s, expected existing CPU-run CUDA-driver warning only. Log:runs/task-74/development/regressions-v3.log; retained fixtures:regression-fixtures-v3. Covers initial_actor,toml_training,input_scaling,actor_pretrain,checkpoint,training,state_training,training_evidence,debug_outputs,models,experiment,learner,selection modules. First broad attempt used stale installed binding lacking build_state_features (39 failures/461passes); selecting retained current Release binding resolved these, revealing one documentation-example count test, updated to scope its own scaling section. Added executable test of new documentation example. No production binding/source changes or environment install changes. Final test environment: PYTHONPATH=$PWD/runs/task-74/development/test-env (source-module symlinks and sitecustomize removing stale editable finder), TASK25_RUN_SOLVER=/tmp/channel-rans-task43-python/run_solver, OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1; interpreter /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python. Matches retained TASK-46 Release binding workflow.
Independent actual-export inspection: both original task-72 hashes verified; normal physical builder plus configured RL model matches raw/applied predictions on1001whole-domain points (rtol/atol2e-15), no optimizer steps/solves/output. Log:actual-exports-inspection.log. Focused v5:22checks pass including doc scaling example. New initial_actor module has21tests. AC1 optional relative paths/default compatibility and all invalid cases pass before output; AC2 both activations physical prediction parity/fresh RL state pass; AC3 source copy/hash/provenance, external mutation/deletion/symlink removal, exact resumed models/optimizers and identity/copy tamper rejection pass; AC4 all502regressions/documented examples pass, docs/training-toml.md updated, only bounded solver SOFTWARE fixtures (no experimental pretraining or RL launch). git diff --check passed. Plan unchanged; no project DoD items configured.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added optional actor.initial_weights for task-72 exports with strict architecture/input/action compatibility, equivalent older scaling metadata, fresh actor-only RL transfer, retained exact source bytes/hash/provenance and checkpoint-owned resume without external-source dependency. Existing defaults preserved. Verified502relevant tests, including21new transfer tests; actual qualified tanh/ReLU exports match1001-point raw/applied predictions without training/solves. Usage/resume limits documented. No experimental RL training launched.
<!-- SECTION:FINAL_SUMMARY:END -->
