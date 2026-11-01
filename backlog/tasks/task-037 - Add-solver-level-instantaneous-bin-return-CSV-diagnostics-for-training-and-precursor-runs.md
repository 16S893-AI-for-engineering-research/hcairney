---
id: TASK-037
title: >-
  Add solver-level instantaneous bin-return CSV diagnostics for training and
  precursor runs
status: To Do
assignee: []
created_date: '2026-11-01 17:36'
labels: []
dependencies:
  - TASK-025
references:
  - TASK-035
  - TASK-036
  - native/src/collector.cu
  - native/include/channel_sgs/solver_collection.inc
  - src/channel_sgs/live_run.py
documentation:
  - docs/returns.md
  - docs/device-returns.md
  - docs/live-run.md
type: feature
ordinal: 40000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Choosing warmup or precursor settling duration requires seeing the current flow response, which cumulative collection averages can hide. Add an optional instantaneous bin-profile diagnostic available throughout solver advancement, independently of the live learner, collection activity, and TASK-035 cumulative diagnostic. Users will inspect the CSV later to identify drift and changes in fluctuation levels; this task does not select warmup durations, add plots or automatic convergence decisions, or claim physical validity.

Support both training warmup/collection and the learner-free TASK-036 precursor settling/measurement windows, with explicit sample context for analysis. Reuse the fixed scoring contract and suitable shared diagnostic infrastructure without duplicating scoring definitions or requiring a dummy learner. Coordinate with TASK-035/036; their references do not make enabling cumulative diagnostics a prerequisite. Keep changes local to the project and leave reference/legacy solver sources unchanged.

Verification scope is deliberately bounded: the only test requiring the actual solver is a short one-episode training diagnostic-off/on unchanged-flow regression based on a suitable earlier simple case. All other verification uses simple CPU/native/device fixtures as applicable, including precursor behavior and transitions. This task adds no actual precursor solver run; TASK-036 retains its own integration obligations. Task creation authorizes no implementation or solver execution.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The human-managed charles_ig.in accepts INSTANTANEOUS_DIAGNOSTIC N with exactly one positive integer N measured in accepted solver steps. Absence disables this diagnostic without creating its CSV. Malformed or duplicate/conflicting directives and unsupported use or missing required scoring inputs fail clearly before flow advancement. Preparation records resolved cadence and output location without rewriting the human input or introducing a competing TOML cadence/output-path setting.
- [ ] #2 The diagnostic is supported in training and learner-free precursor runs, independently of COLLECTION_DIAGNOSTIC and any active collection accumulator. Training warmup and collection, and precursor settling and every measurement window, are eligible. No learner, replay, optimizer, dummy episode, or artificial collection window is required solely for instantaneous diagnostics. Qualification of unrelated solver run modes is outside scope.
- [ ] #3 Regular samples occur after every N accepted steps counted from the start of each solver run segment. Cadence is continuous across training episode boundaries and precursor settling/window transitions; counters do not reset at those boundaries. Also record the initial state before advancement and the final successfully completed run step, with no duplicate endpoint when a regular and final sample coincide. Record an unambiguous sample reason, including combined reasons if applicable. Internal phase boundaries do not force extra samples; learner-wait pauses generate no additional samples.
- [ ] #4 Each sampled bin score uses the current post-step streamwise velocity from all scored owned cells, fixed saved bin membership/labels, volume weighting, prepared reference and existing positive normalization floor. U_obs_b(t) is the volume-weighted current bin velocity; z_b(t)=(U_obs_b(t)-U_ref_b)/max(abs(U_ref_b),U_floor); returns are -abs(z_b(t)) and -(z_b(t)*z_b(t)). There is no temporal averaging, cumulative/moving window, average of earlier errors, or average of per-cell errors. The initial sample uses the corresponding initial velocity state. Source precision and units follow the existing solver/scoring contract; globally reduce sources before scoring rather than averaging rank-local errors.
- [ ] #5 A separate instantaneous-diagnostic.csv in the run output directory contains one row per bin per sampled endpoint. It retains bin identity/label, observed and reference bin velocity, signed normalized discrepancy z_b, absolute and squared negative bin returns, and volume-weighted global absolute and squared returns in an unambiguous documented representation. Values are finite and written with sufficient numeric precision for independent verification; scoring inputs/contract identity are traceable through retained run provenance.
- [ ] #6 Every row retains run identity/type, actual deployed actor/policy identity, solver step/time, phase, phase_step, and elapsed accepted steps/time since the current actor/policy installation where applicable. Training samples identify their episode and warmup/collection phase; precursor samples identify settling or measurement and the applicable measurement window. Non-applicable episode/window fields are empty, not invented identities. Follow existing episode/window identifiers and document indexing conventions. Phase_step counts accepted steps within the current phase/window; initial state is explicitly identified with phase_step=0 and no implication that a step completed.
- [ ] #7 Sample context is captured for the state being observed: a post-step sample belongs to the episode, policy, phase and window that produced the completed step, even when boundary handling immediately advances counters or installs the next policy. The last settling step remains settling; the last measurement step remains in its completed window; the last collection step remains in its completed episode. Initial-state policy/context semantics are explicitly documented rather than attributing an initial flow to an actor that has not advanced it.
- [ ] #8 Each restarted solver invocation uses a fresh CSV and fresh sampling cadence while retaining actual solver step/time and source-state provenance. Diagnostic counters are not restored and earlier CSVs are not appended to. File creation is exclusive; output is progressive and flushed after every sampled endpoint. Creation/write/flush failures stop clearly. Interrupted runs retain completed flushed records but are not represented as successful completed runs; interruption does not fabricate a successful final endpoint.
- [ ] #9 Enabling instantaneous diagnostics changes no solver fields, accepted-step sequence, phase/window/episode lengths, policy installation or scheduling, parameter noise, learner updates, replay contents, cumulative collection accumulation, terminal scores or training labels. Both diagnostics can be enabled independently or together. Disabled behavior remains compatible with existing runs.
- [ ] #10 Simple fixtures independently check instantaneous arithmetic from known fields, volume weighting and normalization, signed discrepancies and both return forms, all-scored-cell selection, and distinguish instantaneous results from temporal/error averaging. Fixture tests cover cadence 1, non-dividing and longer-than-run intervals, initial/final de-duplication, continuous cadence and correct context at episode/warmup/collection/settling/window transitions, actor changes, restart-segment behavior, configuration rejection, output failure/flush handling, and disabled and joint-diagnostic behavior. No additional actual solver test is required for these cases and no tolerance is enlarged to fit a failure.
- [ ] #11 The only required actual-solver regression is a short one-episode training diagnostic-off/on comparison using a pinned suitable earlier simple case, identical numerical inputs/seeds/settings, fresh identities/directories, and diagnostic samples in both warmup and collection. Require exact equality of matching retained flow/source fields, final restart numerical state including retained controller/wall/filter histories as applicable, final collection scores/training labels, and deployed policy identity/scheduling. Exclude only expected identity/path/timestamp/timing/diagnostic-setting metadata differences. Investigate any numerical difference without substituting tolerance-based acceptance. Use a fresh matched off/on pair if historical retained output is incompatible; fixture evidence is not actual solver evidence.
- [ ] #12 Documentation specifies the directive, fixed CSV location/schema, equations/units/precision, continuous cadence, initial/final behavior, phase/episode/window ownership and indexing, pause/restart/interruption/error behavior, and independent use in precursor and training. It explains that stable-looking instantaneous fluctuations or cumulative smoothing do not establish convergence, that this diagnostic alone cannot establish adequate warmup for every flow quantity, and that plotting, automatic warmup selection and physical/useful-learning claims are outside scope.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Before expensive builds or any GPU/CFD execution, pin the exact earlier one-episode case, applicable baseline or matched off/on commands, numerical inputs/build/settings and comparison field inventory. Declare finite CPU/build/GPU/CFD wall-time, step, host/device-memory and output budgets and obtain explicit execution approval. Historical approvals are not inherited; retain fail-closed idle-GPU/resource checks, fresh outputs, finite supervision and no unapproved retries or production-length runs.
- [ ] #2 Retain reproducible commands/results, changed paths, input/build identities, example CSV rows spanning relevant contexts, independent fixture scoring/context reports and the exact unchanged-flow comparison report. Record measured short-run overhead and finite output/memory accounting; do not infer production performance from the small case.
- [ ] #3 Clearly distinguish fixture verification from the single actual-solver training regression. Precursor support and transition behavior are fixture-tested, not actual-solver verified by this task; no extra precursor solver execution is required here, and TASK-036 retains its separate handoff/integration obligations. Do not close this task with its required one-episode unchanged-flow regression unverified.
- [ ] #4 Retain user-facing enablement/examples and explicit integration boundaries with TASK-035/036, including any blocked checks or remaining restrictions. Confirm no cumulative-diagnostic dependency, learner requirement or scientific-setting override was introduced, and make no long-run reliability, convergence or physical-validity claim.
<!-- DOD:END -->
