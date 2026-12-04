---
id: TASK-003
title: Implement mesh-bin preprocessing and artifact validation
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 05:43'
labels:
  - stage-1
milestone: m-0
dependencies:
  - TASK-001
references:
  - implementation_plan.md
type: task
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.3. Source: implementation_plan.md §§5, 9, and §8 Stage 1. The user-approved decisions below supersede the original approximately equal-count, separate-halves-only binning proposal; updating the source plan is implementation follow-through, not part of this clarification-only edit.

## Purpose and scope
Provide a standalone CPU-only preprocessing tool and validated saved mapping shared by scoring, local-return assignment, and optional bin-based tracking. Support construction from a mesh, reassignment of another mesh to saved numerical boundaries, and read-only validation. Exclude live solver reductions, reward calculation, tracking selection, learning, and solver-hook implementation.

## Agreed bin construction
- Initial input: mesh/level1/restart.mles. Use signed cell-centre y in the mesh/solver units; centreline is y=0. All physical cells are owned, scored, and eligible for tracking. Exclude solver-created halos and reject duplicate ownership rather than inferring it from repeated IDs.
- Construct one bin per detected wall-normal layer, not approximately equal-count bins. Discover layers with configurable absolute coordinate-grouping tolerance, default 1e-12 in solver units. Use deterministic grouping that cannot depend on input row order; document the precise grouping rule.
- Keep lower, centreline, and upper bins explicitly distinguished. A layer within the centreline tolerance is kept whole in one dedicated centreline bin, not split by the raw signs of round-off-sized coordinates. For the supplied mesh, expect 23 lower bins, one centreline bin containing 2,048 cells, and 23 upper bins: 47 total. Bin count is discovered, not a forced target; the previously discussed 10 bins per half is superseded.
- Place internal edges midway between neighbouring layer centres; define and save the deterministic representative coordinate used for each layer. Physical outer edges are y=-1 and y=+1 for this mesh. Make the required geometry/bounds explicit for other meshes rather than guessing walls from extreme cell-centre positions.
- At an exact shared edge, assign a cell to the bin with smaller signed y (not the bin nearer a wall). Interior intervals are (lower_edge, upper_edge]; the lowest interval also includes the physical lower endpoint. Include both physical outer endpoints. Reject nonfinite coordinates and out-of-range cells; do not clamp or silently extrapolate.
- Layer-grouping tolerance applies during construction; it must not silently shift saved numerical edges or change exact-edge assignment when reusing boundaries.

## Saved definitions and per-mesh membership
Freeze numerical edges and boundary rules for a run. Allow the same definitions to be reused with another mesh without rediscovering layers or moving boundaries. Generate fresh global-ID membership, counts, volumes, and mesh identity for each mesh; never reuse old IDs as a cross-mesh correspondence. Reused bins need not match the new mesh layers. Reject empty bins and incomplete/overlapping coverage. Record whether boundaries were constructed or reused, and retain a boundary-definition identity distinct from the mesh-specific mapping identity.

The saved, versioned artifact must record mesh identity, ID convention, units/coordinate convention, population, construction settings/tolerance, layer representatives where relevant, explicit lower/centreline/upper labels, numerical boundaries and endpoint rules, global-ID membership, counts, and volume sums. Validate these relationships on read, not only during generation. All downstream consumers initially use this same mapping. Equal-bin reward gives equal weight to all declared bins despite unequal cell counts/volumes. TASK-005 supersedes the original scoring handoff: volume-weighted observed and prepared-reference bin means precede normalization/error. Global-volume return may change with bin membership; freeze and identify the partition. Historical Task3 preprocessing verification remains historical, not verification of the new return objective.

## Standalone command-line workflow
Provide documented standalone commands for (1) constructing bins from a mesh, (2) assigning another mesh to saved boundaries, and (3) read-only validation of an existing mapping. No CharLES/GPU startup is required. Use the existing strict TOML configuration system for settings and paths, with config-relative paths and no scientific setting overrides via command line or environment. Exact command names and artifact encoding are implementation choices. Separate explicit artifact-producing commands from read-only inspection/validation.

## Mesh IDs and current evidence
The supplied MLES v5 file has no separate icv_global record. Its zero-based global cell ordering supplies IDs 0 through 133119, tied to this mesh identity. Source inspection of the selected CharLES shows that original global indices are carried into icv_global during redistribution/reordering and used to restore global ordering for solution output. Do not substitute post-reordering local indices. This supports the proposed contract but does not constitute a running-solver verification or a guarantee across remeshing, mesh rewriting, or other uninspected solver workflows. Document the supported unchanged-mesh startup/restart scope and unavailable checks explicitly.

## Session and implementation boundary
This conversation authorizes task clarification only, not source changes or solver execution. No further user design decisions are blocking; routine implementation choices are delegated within these rules. Before eventual implementation, review prerequisite task handoffs and current code and record a bounded CPU test/smoke-test budget. No GPU/CFD or expensive validation is implicitly authorized. Keep project-owned implementation local under channel_sgs; external/reference source inspection is read-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 CPU-only preprocessing reads the supplied MLES mesh cell centres and volumes, uses mesh-scoped zero-based global cell ordering as persistent IDs, and explicitly defines the physical owned/scored/tracking-eligible population while excluding halos. Nonfinite coordinates and nonpositive/nonfinite volumes are rejected; the supported ID persistence scope and limits are documented.
- [x] #2 New-boundary construction uses configurable absolute layer tolerance (default 1e-12 solver units), deterministic row-order-independent grouping and layer representatives, one bin per layer, and a dedicated whole centreline-layer bin. The supplied mesh produces 23 lower + 1 centreline + 23 upper nonempty bins, with 2,048 centreline cells; no forced equal-count balancing or default of 10 bins per half remains.
- [x] #3 Saved internal edges are midpoints between neighbouring layer representatives, outer edges are explicit physical bounds (-1 and +1 for the supplied mesh), and exact shared-edge ties go to the smaller-signed-y bin. Intervals are (lower, upper] except the lowest also includes its lower endpoint. Both physical endpoints are covered; out-of-range cells are rejected rather than clamped.
- [x] #4 A versioned saved artifact records mesh and boundary-definition identities, ID/coordinate/unit conventions, construction or reuse mode, settings, layer representatives where applicable, numerical edges and endpoint rules, lower/centreline/upper labels, complete global-ID membership, counts, volume sums, and scored/eligible population. Read-time validation checks structure and consistency and verifies membership against the associated mesh when supplied/required.
- [x] #5 Reusing saved definitions on another mesh preserves the exact numerical boundaries and tie rules without rediscovering layers or shifting edges by tolerance; it generates and validates new mesh-specific IDs/membership/counts/volume sums. Duplicate ownership, missing or overlapping membership, invalid/unordered boundaries, empty bins, inconsistent identities/statistics, and impossible geometry/population requests are rejected clearly.
- [x] #6 Standalone documented CLI entry points construct a mapping, reuse existing boundaries with another mesh, and validate an existing mapping read-only, without CharLES or a GPU. Settings/paths use closed TOML schema validation and config-relative resolution; no scientific CLI/environment override layer is added. Read-only inspection/validation does not write artifacts or start runtime components.
- [x] #7 Small deterministic CPU fixtures cover complete coverage, lower/centreline/upper separation, unequal volumes/counts, layer grouping tolerance and row reordering, round-off-sized centreline signs, midpoint construction, every exact shared edge and both physical endpoints, out-of-range rejection, invalid inputs/artifacts, and unchanged-boundary reuse on a different mesh. A bounded supplied-mesh smoke test verifies 133,120 cells, 47 bins, expected centreline membership, and valid totals.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
- [x] #4 Document standalone construct/reuse/validate commands with runnable TOML examples, artifact schema and identities, tolerance/grouping/representative rules, exact-edge and outer-bound rules, and downstream centreline-bin handling; align implementation_plan.md with the agreed layer-based design. Record bounded supplied-mesh results and supported unchanged-mesh ID persistence scope without claiming unperformed CharLES validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review prerequisite handoff, strict config/CLI, and read-only MLES/ID source evidence.
2. Test-first CPU mesh reader and deterministic layer boundaries, then validated versioned JSON mappings and fixed-boundary reuse.
3. Extend closed TOML and standalone construct/reuse/validate commands; document examples, schema/identity/ID limits, and align source plan.
4. Run bounded CPU regression, corruption/edge fixtures, and supplied-mesh CLI smoke checks; record exact commands/results and unavailable solver checks.
Budget: each CPU test/smoke command at most 120 seconds; total test execution at most 10 minutes, supplied mesh at most 6 reads for smoke verification beyond routine development. No GPU, solver initialization, CFD, or expensive validation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification only; implementation has not started and all acceptance/DoD checks remain unchecked.
Read-only mesh inspection: mesh/level1/restart.mles, MLES v5, 133,120 physical cells; SHA-256 31da0b67a6cb23e687a739619326be109ccf91f8b231cdff5ff2d0d368fd7e34. x_cv and vol_cv are stored directly; all inspected coordinates are finite and all volumes finite/positive. Cell-centre y range approximately [-0.9775506639012146, +0.9775506639012146]; embedded mesh settings place walls at -1/+1. At anchor grouping tolerance 1e-12, observed 47 layers; maximum within-layer spread 1.22e-15, minimum between-layer gap 1.40e-5. Centreline layer: 2,048 cells spanning approximately [-7.68e-17, +7.75e-17], only six exactly zero. Raw sign assignment would split that layer, motivating the dedicated centreline bin. These are exploratory read-only findings, not tests of an implemented bin builder.
ID source evidence under ../charles_sources/CharLES_Save_newNudging_BL_TensorSGS/: src/common/cti_solver_mles.cpp:1058-1113 reads cell arrays in global file ordering; src/common/cti_solver_loadBalance.cpp:4243-4259 preserves original global indices through redistribution into icv_global; src/common/cti_solver_sles.cpp:1651-1694 uses icv_global for global-order solution output. Reinspect relevant source paths during implementation; no solver initialization/export comparison or GPU/CFD run was performed.
Agreed rules replace the original task equal-count binning language. No source/plan/docs edits were authorized in this clarification session. A successor must align implementation_plan.md and user documentation during implementation and clearly distinguish source-inspected ID support from solver-tested persistence.

Baseline: 103 CPU tests passed (0.79 s). Test-first missing mesh API/reader/CLI failures reproduced; current suite 161 passed (1.54 s). Implemented standard-library-only MLES v5 reader, anchor-grouped layers, exact-edge assignment, self-consistent JSON artifact and fixed-boundary reuse, closed TOML and explicit CLI commands. One bounded supplied-mesh read verified expected SHA-256, 133120 cells, 47 bins (23/1/23), 2048 centreline cells, total volume 34.176414306856884. Read-only reinspection confirmed selected CharLES original-global-ID redistribution and output-restoration paths; no solver execution. Remaining: malformed-file fixtures, standalone supplied-mesh smoke and documentation/final review.

Completed implementation authorized by the current user request; the earlier clarification-only restriction is historical. Changed paths and full successor handoff: docs/verification.md TASK-003 section and docs/mesh-bins.md. New src/channel_sgs/{mesh_bins,mesh_io,mesh_workflow}.py; updated cli/config/inspection; new tests/test_mesh_bins.py and tests/test_mesh_cli.py; three examples/mesh-bins-*.toml; scripts/check_mesh_bins.py; README/configuration/source plan/verification docs and artifacts ignore rule. No external/reference source changes or new runtime dependencies.
Resolved contracts: absolute anchor/min grouping (default 1e-12), min/2+max/2 representative; one bin per layer, whole centreline group, explicit physical walls; exact shared edges to smaller signed y; no reuse snapping/grouping; all physical cells owned/scored/eligible without solver halos; reject duplicate IDs. JSON v1 embeds y/volumes/global IDs/bin membership for recomputation and distinct frozen-boundary/mesh-specific mapping identities. CLI validation requires associated mesh; source mapping reuse checks embedded consistency without claiming absent source-mesh verification. Construction never overwrites existing files. Full rules/settings/limits serialized and documented.
Final local command .venv/bin/python -B -m pytest -q -p no:cacheprovider => 179 passed in 2.02 s (103 existing + 76 new); .venv/bin/python -m pip check passed; Python 3.13.13. bash scripts/check_isolation.sh > /tmp/channel-sgs-task3-isolation.log 2>&1 => exit 0, wheel build/clean offline install/dependency/CLI checks passed, 179 tests in 1.18 s on Python 3.11.5 with references/solver/checkout hidden and network disabled. git diff --check and explicit new-file whitespace/import/symlink review passed.
.venv/bin/python -B scripts/check_mesh_bins.py => PASS for construct/validate/reuse/validate; 133120 cells, 47 nonempty bins = 23 lower + 1 centreline + 23 upper, centreline 2048 cells, volume 34.176414306856884. Mesh identity sha256:31da0b67a6cb23e687a739619326be109ccf91f8b231cdff5ff2d0d368fd7e34; boundary sha256:e664a3405184888526df9f11c4c6db1a043939c787798386f68b12df737fe10d; constructed mapping sha256:afaf60bd4651946f50520b05518788effe3607a0d641cd6ff7d8c013c00767a5. Temporary smoke artifacts removed. Five supplied-mesh reads total, all checks within recorded CPU budget. Different-mesh unchanged-boundary reuse tested with small real MLES fixtures.
Implemented/small-test/supplied-mesh verified: all in-scope preprocessing and artifact workflows. Long-run verified: none. Blocked in-scope checks: none. No CharLES initialization/export comparison, GPU/CFD, physical validation, reward/tracking implementation or later milestone gate claimed. Source-inspected ID support only for unchanged-mesh startup/restart; remeshing/rewriting guarantees unavailable. No deferred longer-run requirement applies to this CPU task; expensive future execution requires explicit approval and owning-task resource/configuration/launch/resume/analysis handoff. Standalone commands, artifact identities, centreline downstream handling and exact test evidence are documented.

User-approved follow-up TASK-031 is complete: recommended example now uses configurable power-law N=14,p=1.25 (29 bins), superseding layer-only recommendation. Legacy 47-bin construction/artifacts remain supported with unchanged identities; original Task3 evidence remains historical. See docs/mesh-bins.md and docs/verification.md TASK-031 for new saved-boundary v2 and successor handling.

TASK-005 corrected the active scoring handoff only; historical preprocessing evidence and completion remain unchanged. See docs/returns.md for the bin-profile objective and partition dependence.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented CPU-only MLES v5 layer-bin construction, fixed-boundary reuse and read-only associated-mesh validation, with strict TOML commands, versioned self-validating JSON identities, examples and documentation aligned to the layer-based plan. Verified 179 local tests and 179 clean-wheel isolated tests; bounded supplied-mesh construct/validate/reuse/validate confirms 133120 cells, 47 bins (23/1/23) and 2048 centreline cells. Exact commands, paths and contracts: docs/verification.md and docs/mesh-bins.md. No solver/GPU/CFD runs or physical-validity claims; running-solver ID checks remain unperformed.
<!-- SECTION:FINAL_SUMMARY:END -->
