---
id: TASK-007
title: Implement actor pretraining and parameter-noise behavior policies
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 22:22'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-006
references:
  - implementation_plan.md
  - docs/dsm-training-data.md
  - docs/observations-actions.md
  - src/channel_sgs/dsm_dataset.py
  - src/channel_sgs/contracts.py
type: task
ordinal: 7000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.2. Source: implementation_plan.md §§3–4, 7, 9, and §8 Stage 2.

Bridge TASK-006 DSM datasets to a compatible pretrained base actor and frozen, reproducible parameter-noise behavior copies. Pretraining supplies a DSM-like starting policy for later learning; it does not establish CFD stability or physical validity.

User-approved scope: optional CPU PyTorch training support, contract-configured actor fitting (configurable hidden widths/depth and relu/tanh activation; default pi5 5→8→8→1 ReLU) and validated pretrained artifacts, explicit Gaussian parameter perturbation, and a small supporting extractor extension to retain all eligible cells. Intended production data are four complete training snapshots and one complete validation snapshot after TASK-006 exclusions, not a fixed subsample. Production acquisition/full fitting are deferred and are not required for infrastructure completion.

Exclude critic implementation/training, GPU execution/inference, solver integration, and TASK-008 deployment snapshot codecs. Keep pretrained training artifacts distinct from deployment snapshots; do not create a competing deployment format. RANS code is inspection-only: /home/hcairney/channel_rans/ may inform settings, but no imports, links, edits or copied reference implementation. Keep project-specific implementation local under channel_sgs; legacy smarties remains unchanged.

Session boundary: future implementation plus small deterministic CPU tests and bounded smoke fits. Announce and document resource limits before execution. No long training, new acquisition, solver build or CFD/GPU execution is authorized. Review prerequisite handoffs, current code and existing user changes before recording an implementation plan. This update records agreed requirements only; leave task To Do until implementation is requested.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 An optional CPU PyTorch actor is built from the resolved observation/action contract, with configurable hidden-layer widths/depth and hidden activation (relu or tanh); pi5 5→8→8→1 ReLU is the default, not a hard-coded restriction. Input width follows the validated feature schema and output remains one linear direct-C_S² scalar. Parameters and optimizer state are float64; stored float32 features are widened exactly without recomputation or extra normalization. It fits a small manufactured supervised fixture using raw-output MSE; clipping remains the separate action mapping. The current training-data pipeline accepts pi5 only and clearly rejects unsupported pi10 datasets rather than silently substituting features.
- [x] #2 Extraction has an explicit all-eligible-cells mode alongside existing fixed-count sampling. Tests cover different eligible counts per snapshot and show that all admitted owned cells are retained without bypassing exclusions or silently subsampling. Production configuration supports exactly four whole training snapshots and one whole validation snapshot; no cross-split leakage or validation-derived initialization is introduced.
- [x] #3 Serialized fitting settings implement the agreed starting initialization, Adam settings, batch/shuffle rules, update-count ceiling, evaluation cadence, checkpoint selection and RMSE-based patience described in the task notes. Tests cover final smaller batches, strict-best/tie handling, cumulative patience improvement, initial/final evaluation and nonfinite failure handling. Counts distinguish optimizer updates from epochs.
- [x] #4 Pretrained artifacts persist finite weights, feature/action/network/precision contracts, dataset identities, initialization and fitting settings, seeds, selected update, training provenance and train/validation metrics. Loading rejects incompatible, malformed, nonfinite or integrity-inconsistent artifacts; save/load preserves predictions. Pretrained weights transfer independently of pretraining optimizer state and any later critic initialization.
- [x] #5 Behavior copies apply theta_behavior = theta_base + sigma*z independently to every trainable weight and bias in float64, with z_i drawn independently from a standard Gaussian using an explicit seed and finite nonnegative scale. Copies are frozen and do not alias or mutate base parameters; no per-cell/action noise or adaptive noise is added.
- [x] #6 Tests establish zero-noise identity, repeatability for the same base/seed/scale, coverage of every weight and bias, and exploration RNG independence from actor initialization and data shuffling. Actor fitting neither constructs a critic nor consumes/couples a future critic initialization RNG stream.
- [x] #7 Full-split metrics are persisted at update zero, every 100 updates and termination: raw and clipped MSE/RMSE, maximum absolute errors and raw out-of-bounds fraction. The selected saved actor reproduces its recorded metrics. Bounded checks distinguish manufactured fitting success, dataset-interface fixtures and an existing-real-compatibility-dataset smoke fit from production/generalization evidence.
- [x] #8 A reproducible production extraction/fitting handoff supports the four-complete-training/one-complete-validation workflow, reports batch updates and epochs, and specifies explicit wall-time/memory/storage limits, commands, expected artifacts, failure checks and resume or fresh-path restart behavior. Full production acquisition/training, an accepted production fit-quality threshold and a CFD exploration-noise scale are not prerequisites for completing this infrastructure task.
- [x] #9 Tests cover the default actor and non-default hidden widths/depth with both relu and tanh, activation-appropriate initialization, fitting and artifact round-trips. Saved architecture metadata matches the resolved configuration; incompatible widths, activations or feature schemas are rejected on load. Parameter-noise behavior copies work across supported configured architectures.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
- [x] #4 Persist all agreed run-affecting settings, dataset and artifact identities, RNG rules and selected-checkpoint provenance; verify selected actor reload and metric recomputation. Keep actor-only transfer separate from optional pretraining-resume state and TASK-008 deployment artifacts.
- [x] #5 Document full-snapshot resource estimates and all-eligible extraction semantics, test differing exclusion counts, and clearly separate infrastructure completion from production fitting, fit-quality acceptance and CFD qualification. Leave deferred production inputs/approvals explicit rather than inventing them.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add test-first all-eligible extraction while preserving fixed sampling and exclusions.
2. Implement optional float64 CPU actor, isolated seeded initialization/noise, bounded Adam fitting and complete metrics/checkpoint stopping.
3. Add integrity-checked actor-only training artifacts and CLI, dataset identities and strict compatibility.
4. Run bounded manufactured, interface and existing-real smoke checks; document production four/one handoff, estimates and fresh-path restart. No production acquisition/training or GPU/solver work.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification and settings (this conversation; no implementation started):

Purpose and readiness:
- Implement and verify the pretraining infrastructure now while user-owned long DSM acquisition waits for resources. TASK-006 is Done. A production-trained actor is not required to close TASK-007; CFD qualification remains later work.
- No additional scientific decisions block implementation. Routine module layout, safe artifact structure and test-fixture choices are implementation responsibilities within established contracts. Read the actual current code and prerequisite handoffs again at pickup; do not overwrite existing user edits.

Data contract:
- Intended production input is FOUR COMPLETE TRAINING SNAPSHOTS plus ONE COMPLETE VALIDATION SNAPSHOT, retaining every eligible owned cell after the settled cap/near-cap, denominator/strain and action-bound exclusions. Never disable exclusions, clip labels, or substitute a fixed sample for completeness.
- Add explicit all-eligible extraction mode because the current fixed per-snapshot count cannot express differing eligible counts. Preserve existing fixed-count behavior and strict validation/provenance. Extend the extractor/settings/docs/tests only as needed for this approved supporting change.
- At 133120 owned cells/snapshot and no exclusions: 532480 training rows, 133120 validation rows, batch size 256 gives 2080 updates per training epoch. 50000 batch updates are about 24 epochs, NOT 50000 epochs. One complete snapshot alone would give 520 updates/epoch. Recalculate from actual admitted counts; retain the final smaller batch.
- Existing real compatibility data are 768 training/256 validation rows from consecutive snapshots; they are pipeline/smoke inputs, not the intended collection or evidence of independent generalization.

Agreed starting model and initialization:
- Optional CPU PyTorch dependency; float64 actor parameters and optimizer state. Keep the foundation usable without the optional training dependency. Build the actor from the resolved contract: hidden-layer widths/depth and hidden activation (relu or tanh) are configurable using existing settings. The default is pi5 inputs, hidden widths [8,8], ReLU, one linear output; it is not a hard-coded architecture. Input width follows the feature schema; output remains a single linear scalar. Current dataset extraction/training supports pi5 only; reject unsupported pi10 data explicitly without expanding this task into pi10 extraction. Action is direct C_S² clipped to default [0,0.5]. Preserve exact stored-feature widening and no adaptive/additional normalization.
- Hidden weights: Kaiming uniform (fan_in/ReLU) for relu; Xavier uniform with tanh gain 5/3 for tanh. Hidden biases zero. Output weights: Xavier uniform with gain 0.01; output bias: mean target over the TRAINING split only, computed once and persisted. Output weights are nonzero, unlike the RANS constant-head scheme. Record initial prediction/error/range diagnostics; the small gain does not guarantee bounded predictions and is not a validated optimum.
- Minimize equal-row mean squared error of the raw linear output against admitted direct raw C_S² targets, not error through clipping. No volume weighting or RANS-specific overlapping/near-wall weighting. Report clipped metrics separately.

Agreed optimizer and batching defaults:
- Adam, constant learning rate 1e-4, betas [0.9,0.999], epsilon 1e-8, weight decay 0, no gradient clipping, dropout 0. Reject nonfinite loss/gradients/parameters rather than silently continuing.
- Batch size 256 (all training rows if fewer). Shuffle once per epoch with a dedicated seeded generator and retain the final smaller batch. Initialization seed 7, shuffle seed 8; exploration requires its own explicit seed/independent stream. Serialize RNG rules and relevant environment/library versions.
- Ceiling 50000 OPTIMIZER/BATCH UPDATES, plus a separately configured wall-time limit. This ceiling is a production starting configuration, not authorization to execute it during implementation. Smoke/fixture fits use much smaller explicit budgets.

Evaluation, selection and stopping:
- Evaluate complete training and validation splits before training, every 100 optimizer updates, and at termination; evaluation may be batched. Persist raw and clipped MSE/RMSE, maximum absolute errors and fraction of raw predictions outside action bounds. Persist resolved settings, counts, update/epoch progress and stopping reason.
- Select the checkpoint with strictly lowest validation RAW MSE; exact ties keep the earlier checkpoint. Every strict improvement selects a new best, regardless of patience tolerance.
- Stop after 5000 updates without a meaningful validation improvement. Meaningful improvement is an absolute decrease of at least 1e-6 in validation RAW RMSE relative to the last patience reference, so smaller improvements can accumulate. A qualifying observation updates the reference and its update index. Evaluate at a due patience boundary before deciding to stop so an improvement can reset patience.
- The 1e-6 tolerance controls stopping sensitivity; it is NOT a fit-quality acceptance threshold. Validate saved selected weights by recomputing metrics. Do not copy RANS coefficient-quality gates.

Behavior and downstream boundaries:
- theta_behavior = theta_base + sigma*z, independent standard Gaussian z for every weight and bias. Explicit finite nonnegative sigma and seed; independent frozen float64 copy, no base mutation or parameter sharing. Zero-noise identity and RNG independence are required. Production sigma is deferred, not a blocker to implementation/testing.
- Critic training/initialization is not part of this task; actor fitting must not construct or seed a coupled critic. Pretraining optimizer state is not part of later actor-only weight transfer (it may be retained separately for pretraining provenance/resume).
- TASK-008 owns float32 deployment conversion/snapshot codecs and later tasks own GPU output parity, solver hooks and CFD qualification. A pretrained artifact must not be presented as a deployable/qualified snapshot.

Reference inspection already performed (read-only):
- /home/hcairney/channel_rans/python/channel_rans/{actor_pretrain,ensemble_pretrain,models}.py informed Adam 1e-4, betas/epsilon, 100-update evaluation, 5000-update patience and 50000-update ceiling. Ensemble pretraining separates strict-best validation MSE selection from 1e-6 validation-RMSE patience. RANS fits use full-dataset gradients; minibatch size 256 and output gain 0.01 are local agreed adaptations. Do not copy RANS 0.4 output bias, coefficient convention, scaling, loss weighting or quality gates.

Deferred user inputs/approval:
- Exact production snapshot paths/times and four/one membership; production extraction/training wall-time, memory and storage approval; acceptable production fit quality; production CFD exploration-noise scale.
- Full-data JSON extraction/storage and fitting may exceed previous fixture limits. Measure/project resource use, implement suitable bounded handling or request an explicit larger budget; do not claim old <=1 GiB / <=100 MiB / <=300 s bounds cover full production data.
- Provide validated templates and exact launch/validation/analysis and resume-or-restart instructions without fabricating unavailable production inputs. No production run is authorized by this clarification.

Authorization for this update: Backlog task text only. No source/dependency/environment edits, tests/fits, solver builds, GPU/CFD, acquisition, acceptance checks or status changes. Task remains To Do; record the implementation plan only when work is actually picked up.

User-approved architecture configurability clarification:
- The 5→8→8→1 ReLU network is the default only. Honor the existing configurable hidden widths/depth and relu/tanh activation settings throughout construction, fitting, artifacts and behavior copies.
- Test default and non-default architectures and both supported activations; validate saved architecture compatibility, not just input/output dimensions. Retain the small nonzero Xavier output initialization and training-only mean output bias for both activations.
- No pi10 dataset implementation, arbitrary input/output semantics, new network families, source edits or execution are authorized by this task-text clarification. All earlier resource/production boundaries remain unchanged.

User approved CPU-only PyTorch installation in .venv: <=2 GiB additional storage, <=10 minutes installation. Checks: one CPU thread, <=2 GiB memory, <=300 s per command, generated outputs <100 MiB.

Implemented optional CPU float64 actors/noise, all_eligible extraction, bounded Adam fitting, full raw/clipped metrics, strict-best and cumulative patience, integrity-checked actor-only artifacts and check/fit/verify CLI. Focused test-first failures confirmed missing APIs, all_eligible validation and malformed environment/batch-count acceptance before fixes. Current small tests include configured relu/tanh architectures, nonfinite optimizer/gradient failures, four/one complete-snapshot synthetic workflow and source-preserving widening. Existing real 768/256 compatibility fit completed 200 updates; selected actor reloaded and reproduced metrics. Production acquisition/full fitting, quality acceptance, GPU/solver/CFD checks remain deferred. Final regression/reporting in progress.

Completed infrastructure under the approved bounded CPU scope. Changed paths: src/channel_sgs/{actor_pretraining,actor_fitting,pretraining,dsm_dataset}.py; tests/test_actor_{pretraining,workflow}.py and tests/test_dsm_dataset.py; pyproject.toml; examples/{actor-fit-smoke.json,actor-fit-production.template.json,dsm-extraction-production.template.json}; docs/actor-pretraining{,-validation}.md; docs/{dsm-training-data,observations-actions}.md; README.md; implementation_plan.md. No solver/reference/smarties files changed.
Resolved settings: configurable contract MLP, default pi5 5→8→8→1 ReLU; relu Kaiming fan_in / tanh Xavier gain5/3; zero hidden bias, output Xavier gain0.01 and training-only mean bias; CPU float64 parameters/all Adam state, stored float32 inputs widened exactly; raw MSE Adam1e-4 betas[.9,.999] eps1e-8 zero decay; batch256 retain final smaller batch; independent seeds init7/shuffle8/explicit exploration; default 50000 batch updates, evaluations zero/every100/termination plus due patience deadlines; strict-best raw validation MSE ties earlier; cumulative absolute RMSE1e-6 patience5000 updates. Frozen independent Gaussian parameter copies. All run-affecting settings/rules/identities/provenance saved. No optimizer-resume state in actor-only artifacts; fresh-path restart only; TASK-008 deployment format remains unimplemented.
Exact bounded commands and full evidence: docs/actor-pretraining-validation.md. Final local regression: timeout 300s bash -c 'ulimit -v 2097152; export OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1; .venv/bin/python -B -m pytest -q -p no:cacheprovider > artifacts/task007-pytest.log 2>&1' => 508 passed, 5 optional external writer skips, 7.35s. Same resource wrapper with bash scripts/check_isolation.sh => clean Python3.11.5 wheel/foundation, 463 passed/7 skipped (2 optional torch modules +5 external writer cases), latest 3.92s; artifacts/task007-isolation.log. pip check and git diff --check pass.
Bounded existing-real 768train/256validation smoke: examples/actor-fit-smoke.json, 200 updates, 66 complete epochs+512 rows, 3 updates/epoch, selected update200. Saved artifact artifacts/task007-qualified-smoke-actor.json (26231 bytes), file SHA256 f25d242d5786b4b951e28cc1ffb872fded00d3b83628bd935481b4f0aa9e4527; all saved code hashes match current source. Full fit process2.98s, peak RSS301884KiB. Validation raw RMSE0.03801416986176257 initially →0.008157028814103615 selected; clipped RMSE0.007907471328786088, out-of-bounds fraction0.01171875. Reload/verify reproduces selected full train/validation metrics exactly. This is consecutive-snapshot compatibility/smoke evidence, not production/generalization or quality acceptance.
Implemented/small-test verified: all criteria, including synthetic complete four/one workflow with differing admitted counts and unchanged exclusions, configured architectures, finite-failure checks, strict artifact rejection, RNG independence and frozen copies. Long-run verified: none. Optional CharLES host writer checks unavailable without explicit external source; no GPU/solver/CFD checks performed. No in-scope checks remain blocked.
Production handoff: docs/actor-pretraining.md and structurally tested templates. Full five-snapshot estimates: ~0.7GiB JSON plus raw input; propose 2GiB output reserve, extraction8GiB/oneCPU/1800s, fitting4GiB/oneCPU/3900s hard with3600s soft/50000updates. Estimates, not measured guarantees or authorization. Exact snapshot paths/times/4-1 membership, approved larger resources, accepted production fit quality and CFD sigma remain user inputs. Full acquisition/fitting and physical/CFD qualification explicitly deferred; no milestone gates claimed passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented optional configurable float64 CPU actor fitting, all-eligible DSM extraction, complete raw/clipped metrics with strict-best/cumulative-patience stopping, integrity-checked actor-only artifacts and reproducible frozen Gaussian parameter-noise copies. Verified 508 CPU tests (5 optional writer skips), clean dependency-free wheel 463 tests (7 optional skips), and a 200-update existing-real compatibility smoke whose saved actor exactly reproduces selected metrics. See docs/actor-pretraining{,-validation}.md for commands, evidence, resource estimates and unexecuted four-complete-training/one-complete-validation production handoff. No critic, deployment codec, production training, solver/GPU/CFD work or physical-validity claim.
<!-- SECTION:FINAL_SUMMARY:END -->
