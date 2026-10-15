---
id: TASK-71
title: Diagnose actor fitting and critic update directions in two stages
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-15 02:53'
updated_date: '2026-10-15 16:37'
labels:
  - decision-needed
dependencies: []
references:
  - python/channel_rans/models.py
  - python/channel_rans/actions.py
  - python/channel_rans/experiment.py
  - python/channel_rans/learner.py
  - python/channel_rans/checkpoint.py
  - python/channel_rans/selection.py
  - python/channel_rans/exploration.py
  - docs/task-40-coordinate-only-experiment.md
  - docs/task-71-stage1-results.md
modified_files:
  - python/channel_rans/actor_fit.py
  - configs/task71-stage1-v1.json
  - scripts/run_task71_stage1.py
  - scripts/report_task71_stage1.py
  - tests/python/test_actor_fit.py
  - docs/task-71-stage1-results.md
type: spike
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Promoted from DRAFT-6 following user approval of a two-stage diagnostic procedure. Similar learned profiles across TASK-40 extended reward/replay variants motivated read-only inspection: zero-bias, positive-coordinate ReLU actors remained nearly linear with inactive first-layer units; log1p(y_plus) tanh actors often plateaued; some runs passed through similar best profiles before clipping-related collapse.

Stage 1 tests direct learning of a prescribed Van Driest coefficient curve without a critic or flow solver. Stage 2 uses a small, separate coordinate-only flow-training pilot to check whether contemporaneous critic-guided actor updates actually improve the matching reconverged objective. The stages are sequential: use direct-fit evidence to select an actor setup before interpreting critic-direction checks. Direct fitting is a diagnosis, not pretraining to be silently carried into flow training, proof of universal representational capacity, or physical validation of Van Driest against the NASA velocity target.

Scope and authorization: the current user request authorizes this Backlog task and its plan only; no implementation, configuration edits, training, flow solves, or changes to existing artifacts are authorized yet. Future work must obtain implementation/launch approval and freeze remaining experimental choices before execution. Keep production defaults, existing TASK-40 outputs, and existing model/checkpoint compatibility unchanged unless separately approved. This is a coordinate-only diagnostic investigation, not the full comparison campaign. TASK-47 remains the later state-only milestone task; do not advance it or bypass its dependencies.

Agreed checkpoint approach: three fixed checkpoints at 50, 200, and 500 actor updates, plus the first substantial-clipping checkpoint and its immediate predecessor where distinct, across three matched seeds. Use the proposed threshold of at least 5% of cells with raw outputs outside [0,1], finalized in the protocol. Do not select only best checkpoints. Existing intermediate selection artifacts contain actors but not matching critics/optimizer state; never pair an earlier actor with the final critic as evidence of the historical update direction. New full diagnostic snapshots are required.

The agreed experimental design is recorded in Implementation Plan as Protocol v1.2 (planning only). Nonzero output-head experiments are excluded. Fresh seed identities must be audited and recorded, and the numerical storage cap must be set after measuring snapshot size during implementation tests, before experiment launch. Exact reporting/artifact conventions and reproducible commands must also be recorded before execution. A mandatory user review and explicit Stage-2 launch approval are required after Stage-1 results, even when the quantitative gate passes. No implementation or experiment launch is authorized by protocol recording. No large reward/replay sweep is implied.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A versioned, user-approved protocol fixes all remaining variants, seeds, budgets, error thresholds, checkpoint triggers, perturbation sizes and numerical-noise criteria before experimental execution; authorization to implement and launch is explicit.
- [x] #2 Stage 1 fits C_target(y_plus)=0.4*(1-exp(-y_plus/26)) on the selected Re550 coordinates using the existing [16,16] actor baseline, both ReLU/tanh activations and both y_over_h/log1p(y_plus) inputs, without critic, replay, exploration or flow solves. Targets and predictions use the same cell locations; endpoints and denser intermediate locations are separately assessed.
- [x] #3 Initialization comparisons isolate hidden-layer changes while retaining the initial constant C=0.4: test ReLU bends distributed across the coordinate range and smaller tanh hidden weights against current initialization. Input centering/scaling is a separate controlled comparison; any nonzero output-head initialization is separately declared and reports its initial error and clipping. Do not confound these with output-map changes.
- [x] #4 Each direct-fit setting has paired raw-output-MSE and applied-clipped-coefficient-MSE fits from identical initial weights, matched training points, optimizer settings and budgets across three seeds. The raw-output loss is diagnostic only and does not remove production action bounds. Short and longer budgets distinguish slow progress from persistent failure.
- [x] #5 Stage-1 artifacts report initial/final and learning-curve coefficient errors, near-wall and whole-channel errors, dense-grid errors, layerwise gradients, inactive ReLU units, tanh saturation and raw/applied output clipping for every seed. Success thresholds prevent a nearly constant outer-channel fit from hiding a missed near-wall rise.
- [ ] #6 Stage 2 starts only after a setup satisfies the agreed direct-fit criteria across all reported seeds, selection is documented, and the user has reviewed Stage-1 evidence and explicitly approved the selection and Stage-2 launch. This user review gate is mandatory even when numerical criteria pass. If none qualifies, report failure and revise the plan rather than silently proceeding. Flow pilots retain constant initial C=0.4; supervised-fit weights are not reused without separate approval.
- [ ] #7 The small Stage-2 pilot uses three matched seed triples, fixed checkpoints at 50/200/500 actor updates, and the first agreed clipping-threshold crossing plus its immediately preceding update where distinct. Selection is predeclared, duplicate checkpoints are removed, and absent triggers, early termination and unavailable checkpoints are explicitly reported; best-policy checkpoints are supplemental only.
- [ ] #8 Every Stage-2 checkpoint preserves the matching actor, critic, optimizer state needed for the proposed Adam step, exact diagnostic batch, actor/evaluation counters, objective and sampling definitions, coordinate transforms, and relevant random states/provenance. Reload reproduces predictions and the proposed update. Existing actor-only checkpoints are not misrepresented as complete historical learner states.
- [ ] #9 With the matching saved critic and last-used batch fixed, calculate a proposed Adam displacement from the post-update snapshot using saved optimizer state. Evaluate independent copies at zero and positive/negative offsets at calibrated sizes with matched case, forcing, initial guesses and convergence criteria. This is a frozen-state proposed update, not the next live scheduled update. Diagnostics leave live training, replay, optimizer and random states unchanged and do not add records to training replay.
- [ ] #10 Stage-2 results compare the critic surrogate change with the matching reconverged training objective and separately report E_volume. They include actual raw/applied coefficient changes, actor-gradient/update sizes, clipping fractions, step sizes, numerical-noise estimates, convergence failures and separate diagnostic solve counts. Zero or numerically unresolved coefficient/objective changes, including fully clipped actors, are inconclusive rather than successful direction checks.
- [ ] #11 Focused automated tests cover target/coordinate correctness, reproducible and independent initialization/loss comparisons, gradient blocking and recovery cases, checkpoint triggering and predecessor retention, snapshot reload and batch/update parity, diagnostic isolation, objective-sign handling, zero-direction/noise outcomes, and failure/budget accounting; existing production behavior remains covered.
- [ ] #12 The final evidence distinguishes actor fitting/optimization limitations, clipping barriers, misleading critic directions, excessive step size and later training deterioration without claiming complete causal separation. Results include every planned seed/case and unresolved questions, with no claim that direct coefficient fitting validates the physical model.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 The approved protocol, remaining-decision resolutions and exact reproducible commands/configuration identities are recorded; implementation and experiment launch approvals are traceable.
- [ ] #2 Stage-1 results and the documented actor-selection gate are complete before Stage-2 execution; any failed gate is reported and not waived silently.
- [ ] #3 Both stages have reloadable artifacts and machine-readable all-seed summaries, diagnostic plots and concise interpretation, including failures, inconclusive checks and actual compute/storage/solve counts.
- [ ] #4 Focused tests and relevant regressions pass with commands/results recorded; snapshot round trips and diagnostic non-mutation checks are included. Test success is not described as scientific validation.
- [ ] #5 Production defaults, existing runs and checkpoint/model compatibility are preserved or any separately approved changes are explicitly documented; the final diff contains no unrelated work.
- [ ] #6 Acceptance criteria are verified against evidence before completion, and the handoff states limitations and recommended next decisions without silently authorizing a larger sweep or changing TASK-47.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
# Protocol v1.2 — agreed design; planning only

This Backlog task is the protocol of record. The user agreed the design in the current conversation, including a mandatory user review before Stage 2 regardless of quantitative success. Implementation and all experiment launches remain unapproved. Amend this numbered protocol through the Backlog CLI and record material revisions and approvals in task notes. Do not describe this revision as execution-ready until the pending items below are frozen.

## 1. Scope and preservation
Coordinate-only diagnostic on the existing Re550 N64 half-channel case (Re_tau=546.73907), CPU float64, actor hidden sizes [16,16]. Stage 1 diagnoses direct coefficient fitting; Stage 2 checks frozen-critic proposed Adam directions against reconverged flow objectives. Neither establishes physical validation or complete causal separation. Preserve production defaults, existing model/checkpoint compatibility and all existing artifacts. TASK-47 remains separate; no broader sweep is authorized.

## 2. Stage-1 comparison matrix
Cross ReLU/tanh with y_over_h/log1p(y_plus), each with three separate variants: current initialization/current input; modified hidden initialization/current input; current initialization/fixed input scaling. This gives 12 settings. No combined modified-initialization-plus-scaling comparison and no nonzero-head experiment in this protocol.

Current initialization: ReLU Kaiming uniform, tanh Xavier uniform gain 5/3, all hidden biases zero. All actor output heads retain zero weights and bias 0.4.

Modified ReLU: draw current seeded Kaiming first-layer weights; retain their magnitudes and assign alternating positive/negative signs. Set t_i=x_min+i*(x_max-x_min)/17, i=1..16, and b_i=-w_i*t_i. Thus the first-layer hidden bends span the interior of the chosen coordinate range. Physical endpoint ranges are [0,1] for y_over_h and [0,log1p(546.73907)] for log1p(y_plus); spacing is in input coordinates, not necessarily physical distance. Leave the second layer unchanged. Zero output-head weights mean the initial OUTPUT is still constant, despite hidden bends.

Modified tanh: multiply both hidden layers' current seeded weight draws by 0.25; retain zero hidden biases. Scaling-only: map the chosen coordinate's physical endpoint range to [-1,1], fixed throughout training, without fitting extrema from data. Scaling must be preserved in artifacts/reload without silently changing production coordinate behavior.

## 3. Stage-1 data, losses and training
Use the existing 64 cell centres, with target C_target=0.4*(1-exp(-y_plus/26)) evaluated at the same points as predictions. Full-batch means all 64 input-target pairs on every update, equal-cell weights, no minibatch sampling. No critic, replay, exploration or flow solves.

Each setting/seed has independent raw-output-MSE and applied-clipped-output-MSE fits from identical cloned initial parameters and fresh optimizer states. Three matched network seeds across all settings; 72 fits total. Raw loss is diagnostic only and does not remove production bounds.

Adam learning rate 1e-4, betas [0.9,0.999], epsilon 1e-8, zero weight decay and no gradient clipping. Short assessment at 1,000 updates; long assessment at 20,000 on the same trajectory. No early stopping on first success.

## 4. Stage-1 assessment and qualification
Near-wall interval: 0<=y_plus<=50. Assess training centres plus 2,001 uniformly spaced physical locations across the half-channel and a separate 501-point uniform near-wall grid; include physical endpoints. Assessment grids do not enter training. Report coefficient RMSE and maximum absolute error; whole-channel equal-cell and volume-weighted errors, regional errors, initial/final errors and learning curves. Report layerwise gradients, inactive ReLU behavior, tanh saturation, raw/applied outputs and clipping for every seed.

Qualification requires whole-channel RMSE<=0.005, near-wall RMSE<=0.005 and maximum absolute error<=0.02 on the training and corresponding dense assessment points, including endpoints. Both loss branches must pass all requirements across all three seeds at 20,000 updates. These are absolute coefficient-fitting criteria, not physical accuracy claims.

Among qualifying settings, prefer those passing by 1,000 updates, then the smallest worst-seed near-wall assessment RMSE taking the worse loss branch, then fewer changes from current behavior. Resolve any remaining tie transparently before selection; do not choose a favorable seed. If none qualifies, stop and revise the plan rather than proceed or infer universal capacity failure.

MANDATORY USER REVIEW: present all-seed Stage-1 results and the proposed selection, including failures and limitations. Passing numerical criteria NEVER automatically authorizes Stage 2. Obtain explicit user approval of selection and Stage-2 launch. Do not transfer supervised-fit weights; initialize the selected setup afresh at C=0.4.

## 5. Stage-2 settings and normal solve budgets
Use TASK-40 local floored-relative velocity reward, identity scaling, equal-cell replay sampling; remaining scientific settings unchanged except selected actor setup. Critic remains [16,16] tanh with log1p(y_plus), current initialization. Actor/critic Adam rates 1e-4/1e-3, eight separately sampled critic steps then one actor step with final critic batch, replay batch 128, capacity 32 complete evaluations, warmup eight, parameter exploration sigma 0.01. Preserve physical case, f=0, M=1, pinned initial C=0.4 velocity profile and numerical controls.

Use three fresh matched seed triples (network/exploration/replay); reuse network components in Stage 1. Audit and record seed identities before launch; no outcome-based replacements. Sequential runs only.

Cap training at 507 attempted evaluations per seed, reaching 500 actor updates with no failures. Routine performance solves at initialization, every ten evaluations and final 507: 52 per seed. Planned maxima across seeds: 1,521 training +156 routine performance +120 diagnostics =1,797 attempted solves. Failed attempts consume budgets; absent/early/unavailable work must be reported, not silently replaced.

## 6. Diagnostic snapshots and threshold trigger
Add opt-in snapshots after completed actor updates 50, 200 and 500, plus the first >=5% clipping crossing and its immediately preceding post-update state. Check all 64 cell centres after every actor update, counting raw outputs strictly outside [0,1]; at least four cells trigger. First crossing means the earliest qualifying update, not each later re-crossing. Update zero is the initialized actor before any actor steps, retained if needed as predecessor to update one. Deduplicate overlaps and report absent triggers.

Maintain a bounded rolling complete predecessor copy so it exists when a crossing is detected. Save matching actor, critic, both optimizer states, exact batch just used, counters, transforms, objectives/sampling metadata and RNG/provenance sufficient for reload parity. Existing actor-only selection exports are not complete learner snapshots.

On independent copies of each post-update snapshot, freeze that critic and last-used batch and calculate ONE further Adam displacement using saved optimizer state. This is the proposed Adam-rule update for that frozen critic/batch, NOT a claim to be the next live scheduled update (which normally follows further critic training). Save base and displacement, bare gradient/update norms and raw/applied coefficient changes. Reload must reproduce predictions and displacement. Diagnostics must not mutate live parameters, optimizers, RNG, replay or training records, and must not add solve records to replay.

## 7. Perturbations and diagnostic solves
Evaluate theta, theta+/-delta and theta+/-alpha_small*delta, where delta is the saved proposed Adam displacement. Applied coefficient change is clipped C(theta+alpha*delta,x_i)-clipped C(theta,x_i), evaluated on all 64 centres; report raw changes separately. Use equal-cell RMS for calibration and also report maximum changes.

Calibrate without flow solves: start alpha_small=0.1 and halve until applied-change RMS is at most one quarter of the corresponding full-step RMS in BOTH signs; allow at most ten halvings. If no distinct smaller probe exists, report it rather than invent a resolved result. Applied coefficient changes below RMS 1e-8 are unresolved. Zero updates, fully clipped/no-change outputs and unresolved changes are inconclusive, not successful direction checks.

Each usable checkpoint has five ordinary solves (base, +/-full, +/-small), plus three tenfold-tighter convergence checks (base, +/-small). All start from the same saved initial velocity profile, with matched case/forcing and finite numerical budgets. Up to five distinct checkpoints per seed, three seeds, eight solves each: diagnostic cap 120, comprising 75 ordinary and 45 tighter attempts. With no clipping event there are nine checkpoints and 72 diagnostic attempts. Deduplication, skipped unresolved probes and failures must be accounted for explicitly, not hidden retries. No coefficient calibration flow solves are planned.

For small-step objective differences, require ordinary and tighter solves to agree on sign and magnitude greater than five times the largest ordinary-to-tight objective shift among base and +/-small. Otherwise report inconclusive. Full-step outcomes are reported, but borderline conclusions remain provisional without separately approved additional checks. Compare critic surrogate improvement with the matching equal-cell local-reward objective, with sign explicit; report E_volume separately.

## 8. Safety, artifacts and tests
Pause the pilot for user review on any unexpected training, learner, solver or storage failure; no automatic retry, rollback, seed replacement or launch of remaining seeds after a failure. Do not delete evidence to meet a storage cap. Count work categories, attempts, failures, unknown work and actual storage separately.

Before implementation, re-read the current referenced code/tests and use test-first development. Bounded automated test fixtures may run the flow solver to test solver/software behavior during authorized implementation. Tests cover target/transforms, reproducibility and independent loss branches, constant initialization, ReLU/tanh/clipping gradients, triggers and predecessor retention, full snapshot/batch/Adam replay, non-mutation, signs, zero/noise outcomes and budget/failure accounting. Distinguish development/test solver work from experimental solve counts and record test commands/results. Stage-1 and Stage-2 EXPERIMENTS must not be executed as test fixtures or hidden in automated tests. They require their separate launch approvals and persistent user-auditable commands, inputs, outputs, software identities, reloadable artifacts and attempt/failure accounting. Fixture outcomes do not substitute for experimental evidence or satisfy scientific qualification gates. Passing tests do not validate the scientific model.

Retain reloadable all-seed artifacts, machine-readable summaries, diagnostic plots, learning curves, software/input identities and exact commands. Report failures/inconclusive outcomes and limitations, not just best profiles. Use the task-finalization workflow before checking acceptance criteria or completing the task.

## 9. Pending freeze items and authorization gates
Before experimental execution: audit/reserve explicit fresh seed triples; set a numerical storage cap after measuring snapshot size during implementation tests; record reporting cadence, exact diagnostic definitions, artifact/reload conventions, commands and configuration identities; resolve remaining exact ties explicitly if encountered. These must not silently expand scientific comparisons or budgets.

Separate gates: (a) explicit implementation approval, (b) implementation/test review and explicit Stage-1 launch approval after pending items are frozen, (c) mandatory user review of Stage-1 evidence plus explicit actor selection and Stage-2 launch approval, even if numerical criteria pass. No gate has been waived and no implementation or launch approval has been given by recording this protocol.

## Authorized execution sequence (current request)
1. Build Stage-1-only diagnostic module alongside existing production code; preserve Actor/action/checkpoint defaults. Test target/transforms and initialization first, then paired fitting, assessment, reload and persistent failure/storage accounting. Small bounded fixture budgets only; no experiment inside pytest.
2. Retain development logs under runs/task-71/development. Measure an Adam-populated Stage-1 snapshot, freeze Stage-1 storage/reporting/commands and audit seed triples in this task before launch. Relevant existing model/action/learner and checkpoint/selection regressions must pass.
3. Execute the exact 72-fit Stage-1 matrix sequentially in a new persistent directory, with all-seed summaries, reloadable initial/1000/20000-update states, sampled curves and diagnostic plots. Pause on unexpected errors; no replacement/retry.
4. Report all Stage-1 results and qualification ranking for mandatory user review. Keep Stage 2 blocked: implement its remaining flow-pilot integration after the Stage-1 handoff, without launching or selecting an actor on the user's behalf. No scientific protocol changes are planned.

## Stage-1 operational freeze (before launch; scientific Protocol v1.2 unchanged)
Authorization: current user request explicitly approves implementation, bounded solver software tests and Stage-1 launch after the following checks/freeze. The earlier planning-only statements are historical and superseded ONLY for implementation/tests/Stage 1. Stage 2 remains unapproved.
Configuration: configs/task71-stage1-v1.json SHA256 d04be688768e66f7b45b4cd949581015b5affe6d3d1ba9408317a118d4c0c351. Explicit triples: S1=7100111/7100112/7100113, S2=7100121/7100122/7100123, S3=7100131/7100132/7100133 (network/exploration/replay). Prior-use audit: rg -uuu -l "\b7100(111|112|113|121|122|123|131|132|133)\b" configs docs scripts tests backlog runs --glob "*.md" --glob "*.toml" --glob "*.json" --glob "*.jsonl" --glob "*.py" --max-count 1; zero matches before reservation, exit=1, retained empty match file development/seed-audit.txt. No outcome-based replacement.
Storage: measured Adam-populated Stage-1 state=15,515 bytes; retained runs/task-71/development/measured-state.pt and storage-measurement.json with hash. 216 states estimated <=3,351,240 bytes plus profiles/curves/plots/provenance. Numerical cap=536,870,912 bytes (512 MiB) across runs/task-71, checked at every reporting boundary; no deletion/retry on excess. This cap applies to current retained work; full Stage-2 diagnostic-snapshot integration and measured-size recheck remain required before its separately approved launch.
Reporting: sequential activation/coordinate/variant/seed/loss ordering from config; 72 fits, 20,000 full-batch Adam updates each, no early stopping. Independently cloned initial weights/fresh optimizers for raw/applied branches. Report update 0, updates 1..10, every 100, and exact 1000/20000; gradients are layer/parameter L2 norms of PRE-update loss at sampled updates, while errors/clipping/activation statistics are POST-update. Initial hidden-gradient blocking captured at update 1. Whole training equal-cell and cell-width volume RMSE, near-training <=50 y+, 2001 whole and 501 near physical-grid RMSE/max errors, raw/applied ranges, strict-outside clipping and separate boundary-or-outside fractions. ReLU inactive unit means preactivation<=0 at every point in named grid; tanh saturated means |activation|>=0.99. Qualification uses APPLIED errors on all four grids for each fitted-loss branch and every seed; raw errors also retained. Stage-1 learning failures are results, not software failures.
Artifacts: runs/task-71/stage1-v1 exclusive output; initial/1000/20000 state-NNNNNN.pt (actor+Adam+settings+loss+counter), profiles-NNNNNN.npz (physical locations/target/raw/applied), settings.json, curve.jsonl, result.json per fit; global manifest.json, progress.jsonl, summary.json plus separately generated report/*.png and report.md. manifest retains input/source copies, hashes, exact argv/cwd, Git head/dirty status/patch and software/thread identities. Reload API: actor,opt,state=channel_rans.actor_fit.load_fit(path); predictions use predict(actor, physical_y_plus_CPU_float64_Nx1), not production model loader. Every saved state is reloaded for centre/endpoint prediction parity; fixture checks Adam continuation parity. Failures retain failure.json and stop the matrix, no retries. Summary ranks all settings but does NOT select an actor or authorize Stage 2.
Exact launch (repository root): export OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1; PY=/home/hcairney/miniforge3/envs/channel-rans-dev/bin/python; "$PY" scripts/run_task71_stage1.py --config configs/task71-stage1-v1.json --output runs/task-71/stage1-v1 > runs/task-71/stage1-v1.console.log 2>&1. Retain shell/exit evidence in runs/task-71/development/launch-stage1.sh and runs/task-71/stage1-v1.exit.
Exact separate report (only after successful launch exit): "$PY" scripts/report_task71_stage1.py --input runs/task-71/stage1-v1 --output runs/task-71/stage1-v1/report > runs/task-71/stage1-v1.report.log 2>&1. Experiments are never pytest fixtures. Stage-1 solve count=0; 1,440,000 planned Adam updates.
Tests already passed: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 TASK25_RUN_SOLVER="$PWD/build/python/cp311-cp311-linux_x86_64/Release/run_solver" "$PY" -m pytest tests/python/test_actor_fit.py tests/python/test_models.py tests/python/test_actions.py tests/python/test_experiment.py tests/python/test_learner.py tests/python/test_checkpoint.py tests/python/test_selection.py -q =>309 passed in 132.17s, including existing bounded solver fixtures; log runs/task-71/development/relevant-tests.log. Additional frozen-launch/no-experiment and activation-behavior tests: "$PY" -m pytest tests/python/test_actor_fit.py -q =>11 passed in 2.71s, log development/stage1-tests-final.log. Expected test-first missing-API failures retained separately in red-*.log. No unexpected test failures; CPU CUDA-driver warning pre-existing. Solver fixtures are development work, not experimental solves. git diff --check passed.
Implementation staged by dependency: this launch includes Stage-1 tooling only. New Stage-2 snapshot/trigger/probe integration remains unfinished and cannot launch; retain TASK-71 In Progress through the user gate.

## Stage-2 implementation authorization and sequence (current user request)
User reviewed Stage 1 and selected [16,16] tanh/log1p(y_plus), fixed endpoint scaling to [-1,1], current hidden initialization, zero head/initial C=.4. Implementation and bounded software tests are authorized. Stage-2 EXPERIMENT LAUNCH IS NOT AUTHORIZED: report readiness and obtain separate approval first.
1. Re-read current evaluation/model/replay/learner/checkpoint code and relevant tests; run recorded baseline.
2. Test-first: add an explicitly versioned, actor-only fixed-coordinate scaling contract, preserving old coordinate/model/checkpoint behavior. Build separate TASK-71 snapshot/proposal/probe tools using existing learner and evaluation paths, not historical actor/final-critic combinations.
3. Test full snapshots, exact last-batch and Adam replay, fixed/first-crossing/predecessor selection, deduplication, non-mutation, perturbation/noise/sign decisions and strict failure/budget accounting.
4. Integrate a separate opt-in sequential pilot runner with persistent provenance, independent work ledgers, reload verification, bounded predecessor retention and all-seed reporting. Freeze exact config/commands without executing experiments.
5. Run focused and relevant regression tests, including small real-solver software fixtures only, with persistent logs/work accounting. Measure full snapshot and evidence storage against existing 512 MiB cap.
6. Report implementation/test evidence, remaining limitations and launch-readiness to user; keep task In Progress and experiments blocked.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning only: promoted DRAFT-6 and expanded it to the user-approved sequential two-stage procedure. No source/configuration changes, implementations, training or diagnostic solves have been performed. Fixed checkpoint counts are agreed; remaining numeric choices and execution approvals are explicit protocol gates.

Protocol v1 recorded from the current user discussion. User agreed fresh seeds, routine TASK-40 performance checks, sequential execution/failure pauses, and actor qualification/selection rules, with an added mandatory user review before Stage 2 regardless of quantitative success. Protocol stays in this task rather than a separate document. Seed identities, measured-size storage cap and exact operational conventions remain pending; no implementation, launch, code/configuration changes or experimental solves are authorized or performed. Status remains To Do because this is planning-only.

Protocol v1.1: user rejected test-fixture-based solver runs in favor of personally auditable evidence. Automated tests must not execute flow solves. Non-solver unit tests remain permitted during authorized implementation. Any solver-based integration checks require separate approval and persistent commands/inputs/outputs/provenance and work accounting. No implementation or launch authorization is implied by this clarification.

Protocol v1.2 CORRECTION supersedes the v1.1 fixture restriction: user permits test fixtures that run the solver to test solver/software behavior. The restriction is on running the actual Stage-1/Stage-2 experiments as fixtures. Experiments must run separately after launch approval with persistent auditable results, not temporary test evidence. Track development/test work separately from experimental budgets. This clarification does not itself authorize implementation or experiment launches.

User authorization (current request): implementation, automated tests including bounded solver fixtures, and Stage-1 experiments approved. Stage 1 may launch only after relevant tests pass and fresh seeds, measured-size storage cap, reporting conventions and exact commands are recorded here. Experiments remain separate from tests with persistent artifacts. Pause for unexpected failures/material design changes. Stage 2 remains blocked pending user review and explicit actor-selection/launch approval.

Baseline: installed channel-rans-dev Python used (base Python lacks Torch; environment discovery only). OMP/MKL/OPENBLAS=1 model/action/learner regression: 129 passed in 7.16s; persistent log runs/task-71/development/baseline.log. Existing CPU-run CUDA-driver warning only. Fresh-seed prior-use audit: rg -uuu over configs/docs/scripts/tests/backlog/runs with md/toml/json/jsonl/py globs found zero matches (exit 1); log runs/task-71/development/seed-audit.txt. Reserve triples (network,exploration,replay): (7100111,7100112,7100113), (7100121,7100122,7100123), (7100131,7100132,7100133). Network seeds reused across all Stage-1 settings; other components reserved for Stage 2 only. Audit limited to retained checkout including ignored runs, not unrelated projects.

Pre-launch review: relevant tests pass; no production source files changed. Audited seeds, measured-size cap, reporting conventions, hashes, exact launch/report commands and approval trace now frozen above before Stage-1 execution. Source identities are also captured in the experiment manifest. No acceptance criteria checked and Stage 2 remains blocked.

## Stage-1 completed — mandatory user-review handoff
Executed the pre-recorded separate launch, exit 0; process/command/console evidence retained in runs/task-71. All 72 fits completed, 1,440,000 attempted/completed Adam updates, zero failed updates, zero experimental flow solves, zero retries/replacements. Experiment elapsed 2154.86224s (35.91min). No unexpected failures or material scientific changes. Separate report command also exit 0.
9/12 settings qualify across all three seeds and both loss branches at 20,000; NONE passes the complete 1,000-update gate. All-seed/both-loss worst dense near-wall RMSE, in protocol rank order: tanh/log1p/scaled 0.000169694960; tanh/y_over_h/scaled 0.000511375545; tanh/y_over_h/current 0.000522026445; tanh/log1p/hidden 0.000780804890; relu/y_over_h/hidden 0.001276065097; tanh/y_over_h/hidden 0.001283762912; relu/log1p/hidden 0.001552830159; relu/y_over_h/current 0.002567393308; relu/y_over_h/scaled 0.002867342688. Nonqualifying: tanh/log1p/current 0.003782561411, relu/log1p/scaled 0.004688481256, relu/log1p/current 0.015583451753. RMSE alone is not sufficient; maximum-error gate retained. No exact ranking tie occurred.
Proposed for USER REVIEW, not selected/approved: [16,16] tanh with log1p(y_plus) mapped by fixed physical endpoints to [-1,1], current hidden initialization, zero head/initial C=.4. For network seeds 7100111/7100121/7100131, both loss branches give near-dense RMSE 0.000169694960/0.000127471729/0.000080569875; largest absolute error across both dense grids 0.001654120612/0.000955098603/0.000510994205. Final training clipping=0 for all six. This remains a longer-budget fit, not a short-budget success.
Failures retained: current tanh/log1p has low cell-centre errors but all seeds/branches fail endpoint max errors (0.03131..0.06773>0.02); current relu/log1p fails all seeds/branches; scaled relu/log1p passes raw fits but applied fits 7100111 and 7100131 fail near-wall max errors (0.02924/0.03104) with 2/64 clipped training cells. These are planned scientific nonqualification outcomes, not unexpected execution failures. Evidence supports optimization/input/initialization limitations and clipping-related differences, not universal representation failure, complete causal separation or physical validation. Stage 1 cannot determine critic-direction or flow-training deterioration causes.
Evidence: docs/task-71-stage1-results.md gives concise all-setting results and limitations. runs/task-71/stage1-v1/summary.json contains all 72 records; per-fit initial/1000/20000 actor+Adam states and physical-grid profiles; 15192 sampled curve rows; 12 all-seed/both-loss diagnostic PNGs under report/. Production defaults/source files and prior runs are unchanged. New diagnostic files are separate, and Stage-1 states are not misrepresented as Stage-2 actor+critic learner snapshots.
Independent post-run audit command (no updates/solves): OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python runs/task-71/development/audit-stage1.py > runs/task-71/development/audit-stage1.log 2>&1. PASSED:72 fits,216 snapshot/profile reloads,36 identical-initial-weight raw/applied pairs,15192 curve rows,216 NumPy-recomputed qualifications,10 original/copied source hashes. Audit source and JSON retained. Review also visually inspected the first-ranked and current tanh/log1p diagnostic plots. Tests remain 309 relevant regression passes plus final 11 Stage-1 passes; existing bounded solver fixtures are development checks only. Expected fault-injection cases remain separate from experiment failure counts.
Development/test work accounting: runs/task-71/development/count-test-ledgers.py retained 149 fixture histories from the relevant regression into development/test-ledgers, with 373 ledger attempt-start events,365 returns,8 starts without returns and1 unreadable line. Exact binding-call count and unlogged fixture setup work are UNKNOWN, because tests deliberately inject failures/corrupt evidence; these ledger counts are not scientific experiment counts. Persisted development/test-work.json records this limit. Stage-1 and Stage-2 experimental flow solves are both exactly ZERO.
Actual retained storage after reports/audit/test-ledger copies/accounting/inventory: 65,428,229 bytes (62.3972MiB), below 536,870,912-byte cap. Accounting: runs/task-71/accounting.json. Integrity inventory command: find runs/task-71 -type f ! -name artifact-sha256.txt -print0 | LC_ALL=C sort -z | xargs -0 sha256sum > runs/task-71/artifact-sha256.txt. 848 entries, all verified with sha256sum -c; inventory SHA256=7c5e5ffb9dee33423d0415d45d0a32e6ba8f5cc09fd1b313bb3a8b5022a51048. Inventory excludes itself. No deletion to meet cap. Tracked/new-file whitespace checks pass (no-index difference exit 1 is expected for new files, not a whitespace error).
Read task-finalization guide and verified Stage-1 AC2..5 against retained evidence; other criteria/DoD remain unchecked. TASK-71 stays In Progress. Stage-2 snapshot/trigger/probe integration and focused tests remain unfinished; its full snapshot size must be rechecked before a future launch. Stage 2 is BLOCKED until the user reviews all-seed Stage-1 evidence and explicitly approves actor selection AND Stage-2 launch. Do not reuse supervised weights, advance TASK-47 or launch a larger sweep.

Current user explicitly authorizes Stage-2 implementation/tests only and requests a report before experiment launch. Actor selection approved as specified above. No supervised-fit weights will transfer; no experimental solves are authorized.
<!-- SECTION:NOTES:END -->
