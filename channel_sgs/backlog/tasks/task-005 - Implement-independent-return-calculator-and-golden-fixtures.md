---
id: TASK-005
title: Implement independent return calculator and golden fixtures
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 05:47'
labels:
  - stage-1
milestone: m-0
dependencies:
  - TASK-002
  - TASK-003
  - TASK-004
references:
  - implementation_plan.md
type: task
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.5. Source: implementation_plan.md §§5–6, and §8 Stage 1. The user-approved bin-profile objective below supersedes the source plan's existing cell-error objective. Updating relevant documentation is required implementation work in this task.

## Purpose and scope
Build an independent CPU reference calculator for terminal returns, with small hand-calculated synthetic fixtures, so later GPU collection can be checked against a separate implementation. The intended target is the mean streamwise velocity profile: compare the volume-weighted observed mean and volume-weighted reference mean within each fixed wall-normal bin. Do not penalize individual cell discrepancies before spatial averaging. Exclude device implementation, training, replay implementation and CharLES integration.

## Agreed calculation
For scored cell i, let V_i be its fixed positive volume, U_ref_i its prepared reference velocity, and u_bar_i its collection-time mean streamwise velocity. For bin b:
- V_b = sum_{i in b} V_i.
- U_obs_b = sum_{i in b}(V_i * u_bar_i) / V_b.
- U_ref_b = sum_{i in b}(V_i * U_ref_i) / V_b.
- D_b = max(abs(U_ref_b), U_floor), using the fixed positive scoring-unit floor already defined by TASK-004 (default 1.0).
- z_b = (U_obs_b - U_ref_b) / D_b.
- E_b = abs(z_b) by default; squared error z_b^2 is also supported.

Both bin means use the same scored cells and volume weights. Average the prepared per-cell reference velocities; do not substitute a reference evaluated at the bin centre. Apply normalization and absolute/squared error only after bin averaging; do not average per-cell denominators or normalized cell errors. Opposite cell deviations within a bin may cancel, as intended for the profile objective.

Returns:
- Local-bin: each tracked cell/row receives -E_b for its own bin.
- Global equal-bin: every tracked row receives -sum_b(E_b)/B.
- Global volume: every tracked row receives -sum_b(V_b * E_b)/sum_b(V_b). This is the user-approved default.

Preserve lower, centreline and upper bins separately; the shared centreline bin participates once. Reuse the saved mapping, including recommended 29-bin power-law and legacy layer mappings, without hard-coding a bin count. All physical scored cells contribute, not merely tracked cells.

## Time averaging and independent fixtures
Use tiny synthetic cell histories with explicit positive collection durations and known volumes, bin assignments and reference values; no realistic flow generation or CFD is needed. Define the interval/sample convention explicitly so unequal-duration examples implement the time integral, not an unweighted sample mean. Support scoring already-computed cell means for later integration as well. Exact API and encoding choices are delegated; actual episode duration and solver timestep are not decisions for this task.

The correct order is temporal averaging per cell, volume-weighted observed/reference bin means, bin-level normalization and absolute/squared error, then return aggregation. Tests must distinguish this from average instantaneous error and the superseded aggregation of individual cell errors. Synthetic checks establish arithmetic/contract correctness, not physical validity or solver integration.

## Bin dependence and retained summaries
Global-volume return is NOT generally invariant to changing the bin partition: regrouping cells changes cancellation before the nonlinear error. Freeze and identify bins for comparable episode returns. Row ordering or processor-style redistribution with unchanged scored population and bin membership must not change the mathematical result (subject to documented floating-point tolerance).

Replace the obsolete per-cell absolute/squared error-sum summary requirement. Versioned summaries must retain per-bin observed volume-weighted velocity sums, reference volume-weighted velocity sums, volumes and cell counts, plus sufficient fixed reference/floor/bin/population/unit and calculation-version identity to reconstruct bin means, denominators, both error choices and all three return modes. Derived values may also be retained but must be checked against their source quantities. Document supported mode changes for the same fixed scoring contract. Do not silently relabel summaries with another reference, floor, population or bin partition; reject unsupported rescoring/rebinning and document which richer data or new evaluation it would require.

## Documentation and downstream consistency
As part of eventual implementation, correct implementation_plan.md (especially §§5–6 and Stage 1), relevant user/configuration/verification documentation, examples and schema descriptions. Remove the old per-cell-error objective, obsolete error-sum requirements and global-volume partition-invariance claim wherever they prescribe this return contract. Review affected downstream task handoffs, especially TASK-012 and TASK-016 and episode-artifact consumers, and align contradictory Backlog requirements through the CLI without implementing those later tasks. Preserve historical verification evidence as historical rather than rewriting it as validation of the new objective.

## Authorization and execution boundary
This conversation authorizes clarification of TASK-005 only: no calculator implementation, documentation edits, acceptance verification or solver execution now. Task remains To Do with all completion checks unchecked. No further scientific design decision blocks implementation within the agreed rules; routine implementation choices are delegated. Before eventual implementation, review prerequisite task handoffs and actual current code, then record a bounded CPU test/smoke budget and implementation plan. Long validation is a handoff, not implicit authorization; no GPU/CFD or expensive execution is authorized. Keep project-specific work local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Calculator forms collection-time means per scored cell, then volume-weighted observed and reference means over the same cells in each bin; normalization max(abs(U_ref_b), U_floor) and absolute/squared error are applied only at bin level. Opposite cell deviations may cancel; reference-at-bin-centre and per-cell-error aggregation are not substituted.
- [x] #2 Local-bin return is the negative error of the row's bin; global equal-bin is the negative equal average of bin errors; global volume is the negative volume-weighted average of bin errors and is the serialized default. Absolute error is the default, squared error is supported, and all six combinations match hand-calculated unequal-volume fixtures.
- [x] #3 Tiny deterministic synthetic histories cover unequal positive collection durations, scoring precomputed cell means, within-bin cancellation, spatially varying per-cell reference values and bin-level floor behavior. Expected answers distinguish the intended profile calculation from individual-cell error aggregation, average instantaneous error and unweighted temporal sampling.
- [x] #4 Fixtures explicitly demonstrate that changing bin membership can change global-volume return; the obsolete partition-invariance requirement is removed. Row reordering and processor-style regrouping with unchanged population/membership preserve results within documented tolerances. Lower/centreline/upper bins remain distinct, centreline is counted once, and supported saved mappings are not restricted to a hard-coded bin count.
- [x] #5 Versioned summaries retain per-bin observed and reference volume-weighted velocity sums, total volumes and counts with fixed scoring-contract identities sufficient to reconstruct both error choices and all three return modes. Read-time validation checks consistency and rejects incompatible inputs or unsupported reference/floor/population/bin relabeling; supported rescoring and rebinning limits are documented.
- [x] #6 implementation_plan.md and all relevant return-related documentation, configuration/schema descriptions and examples agree with the bin-profile objective, defaults, summary requirements and bin-partition dependence. Contradictory downstream task requirements/handoffs are identified and aligned using the Backlog CLI, without implementing downstream work.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
- [x] #4 Document the exact time-averaging input/interval convention, bin-mean/reference/normalization formulas, defaults, summary schema/version/identities, compatibility limits and successor obligations; include reproducible hand-calculated fixtures and their bounded CPU verification evidence.
- [x] #5 Record the documentation/example paths updated and downstream tasks reviewed or amended; remove active contradictory cell-error and partition-invariance requirements while preserving historical evidence. Clearly state that task clarification alone did not implement or verify the new objective.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Implement a binary64 CPU calculator using validated saved mappings and prepared references; accept complete ID-aligned cell means or post-step interval velocities with explicit positive durations. Use temporal means, then observed/reference volume-weighted bin means, then normalization/error and return aggregation.
2. Test first against hand-calculated unequal-volume/duration fixtures, cancellation, floor/reference variation, all six modes, partition dependence, ordering/regrouping and both saved boundary versions.
3. Add strict serialized return defaults and versioned JSON summaries bound to an externally expected scoring contract. Retain bin observed/reference weighted sums, volumes/counts and identities; permit only explicit error/aggregation changes, rejecting reference/floor/population/bin changes.
4. Correct active documentation/examples and align downstream TASK-012/014/016 requirements through CLI, preserving historical evidence.
5. Run bounded CPU regression, JSON round-trip/example smoke and isolated wheel tests, then record exact evidence and successor limits. Budget: <=120 seconds per command and <=10 minutes total test execution; tiny synthetic data only, no supplied-mesh runs required, no GPU/CharLES/CFD or expensive execution.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification: reward targets the mean velocity profile, comparing volume-weighted observed and prepared-reference means within each bin before normalization/error. Global volume is the default; absolute error remains the default; all three return modes and squared error are supported. This supersedes the original cell-error aggregation, error-sum summary and partition-invariance requirements. Eventual implementation must update relevant documentation and downstream contracts. This edit changes the task specification only; no code/docs implementation, tests, acceptance checks or solver/GPU/CFD execution performed. Status remains To Do.

Implementation now authorized and complete under the current request; earlier clarification-only restriction/To Do note is historical and did not itself implement or verify anything. Reviewed prerequisite handoffs/current code and recorded CPU budget before work.
Changed paths: new src/channel_sgs/returns.py, tests/test_returns.py, docs/returns.md, examples/returns.toml, examples/return_fixture.py; updated src/channel_sgs/{config,inspection}.py, README.md, implementation_plan.md, docs/{configuration,mesh-bins,reference-profile,verification}.md. No external/reference/solver modifications or new dependencies.
Resolved contract: binary64 all-scored-cell temporal means; post-step sample constant on its preceding strictly positive-duration interval (no start/warmup), or precomputed complete cell means. Then volume-weighted observed/prepared-reference bin means over identical cells, bin denominator max(abs(U_ref_b),U_floor), then absolute/squared error and aggregation. Defaults serialized as contract_version=1, global_volume, absolute. Preserve lower/centreline/upper and count centreline once; no hard-coded bin count. Global-volume is partition-dependent; fixed-membership row/processor regrouping is mathematically invariant within documented 1e-13 small-fixture roundoff tolerance.
Summary v1/calculation bin-profile-temporal-volume-means-v1 retains observed/reference weighted velocity sums, volumes/counts, full reference/floor/units and mesh/population/mapping/boundary identities, temporal convention and settings; derived errors recomputed. Read-time validation requires independently expected scoring_contract(mapping,reference), not the incoming contract. Hashes establish consistency, not authenticity or proof of producer accumulation. Explicit same-contract error/aggregation changes supported; reference/floor/units/population/rebin relabeling rejected even with rehashed payload. New fixed contracts require retained complete cell means/IDs/volumes/geometry and compatible new artifacts or new evaluation. Reference/mapping artifact versions unchanged; legacy per-cell denominators are not used; resolved config identities change with new defaults.
Budget <=120s per CPU command, <=10min total test execution, tiny inputs only; all checks within budget, no supplied-mesh/GPU/CharLES/CFD runs. Baseline 300 passed in 4.14s. Test-first missing calculator API and missing serialized defaults failures reproduced. Final .venv/bin/python -B -m pytest -q -p no:cacheprovider tests/test_returns.py => 58 passed in 0.40s; full same command without test path => 358 passed in 9.74s. bash scripts/check_isolation.sh > /tmp/channel-sgs-task5-isolation.log 2>&1 => exit 0, clean wheel/offline installation/dependency/CLI checks, 358 tests in 4.08s with checkout/solver/reference projects hidden and network disabled. Local Python 3.13.13, isolated 3.11.5; pytest 9.1.1. .venv/bin/python -m pip check, git diff --check and new-file whitespace/import/symlink review passed.
.venv/bin/python -B examples/return_fixture.py printed all six hand-calculated results and successfully wrote/read/removed temporary summary. .venv/bin/python -B -m channel_sgs inspect examples/returns.toml with and without --json both exit 0; parsed JSON asserted serialized defaults and full_run_ready=false. Exact commands/evidence/limits, hand arithmetic/API/schema and successor obligations: docs/verification.md TASK-005 and docs/returns.md.
Reviewed TASK-012/014/016 and TASK-015/018 consumers. Through Backlog CLI replaced contradictory TASK-012 cell-error requirements, added summary v1/identity acceptance requirements and handoffs to TASK-014/016, corrected TASK-003 active partition-invariance claim and annotated TASK-004 legacy denominator handoff. Historical evidence preserved/explicitly annotated, not rewritten as new-objective verification. Persisted downstream requirements verified through CLI reads. Backlog search remote refresh lacked SSH credentials; local task reads/updates succeeded. No later implementation started.
Implemented/small-test verified: all in-scope CPU arithmetic, inputs, summaries, settings, docs/handoffs. Long-run verified: none. Blocked in-scope checks: none. GPU/device tolerances/parity, solver timing/IDs/startup, CFD, scientific validity, replay admission and later milestone gates remain unimplemented/unverified. No deferred long run applies; no validated CFD config/checkpoint/launch/resume/analysis command exists here. Future expensive execution requires explicit approval and owning-task resource/configuration/command/artifact/pass-fail handoff. TASK-012 must compare device sums to this independent CPU implementation; TASK-014 must retain source summaries/provenance; TASK-016 must validate independently expected fixed contracts and reconstruct labels.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented independent CPU bin-profile returns with duration-weighted or precomputed full-cell means, all six mode/error combinations, strict serialized defaults and fixed-contract summary v1. Verified 358 local and 358 clean-wheel isolated CPU tests, six-result example/JSON round-trip and read-only inspection smoke; documentation and downstream TASK-012/014/016 handoffs aligned, historical evidence preserved. Exact commands/contracts/limits: docs/returns.md and docs/verification.md. No solver/GPU/CFD execution or physical-validity claim.
<!-- SECTION:FINAL_SUMMARY:END -->
