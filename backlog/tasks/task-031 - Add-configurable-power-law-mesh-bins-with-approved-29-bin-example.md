---
id: TASK-031
title: Add configurable power-law mesh bins with approved 29-bin example
status: Done
assignee:
  - '@pi'
created_date: '2026-10-25 03:59'
updated_date: '2026-10-25 04:09'
labels: []
dependencies:
  - TASK-003
references:
  - docs/mesh-bins.md
ordinal: 31000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user now prefers smoothly increasing bin widths and non-increasing cell counts from each wall toward the centre, rather than one bin per detected layer. Approved formula: d_j=h*(j/(N+0.5))^p, mirrored about zero with a shared central bin. Supplied-mesh choice N=14, p=1.25 gives 29 bins, twelve outer bins of 8192 cells and seventeen core/central bins of 2048. Keep the edge function and parameters configurable, preserve existing artifacts and layer construction, and do not overwrite user artifacts. This supersedes layer-only construction for the recommended example, not historical Task 3 evidence. CPU-only implementation; no solver/GPU execution.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Closed TOML selects layers or power_law and validates configurable bins_per_side/exponent; the recommended example uses 14 and 1.25 without changing omitted-setting legacy behavior.
- [x] #2 Power-law construction produces mirrored edges with one shared central bin and explicit symmetric physical bounds, increasing widths and non-increasing counts from each wall including centre; rejects invalid parameters, empty bins and violated count constraints.
- [x] #3 Versioned definitions serialize the selected function, parameters and validation rules; old mappings remain readable with unchanged identities; new read/reuse validates saved definitions without moving edges.
- [x] #4 Small CPU fixtures cover numerical formula, symmetry/centre, endpoints, invalid configuration/artifacts, reuse and constraint failures; bounded supplied-mesh smoke confirms 133120 cells, 29 bins, 14/1/14 regions, 2048 central cells, widths/count ordering and valid totals.
- [x] #5 Update standalone construct/reuse/validate examples and source plan/docs with exact formula, count plateau meaning, compatibility, failure handling and reproducible commands; record results and no solver/GPU claims.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect existing implementation/handoff and run baseline tests.
2. Test-first add power-law construction and independently versioned boundary definition, preserving layer mapping identities and exact-edge rules.
3. Extend closed TOML and CLI reports/examples; validate monotonic counts and strictly increasing widths without adjusting edges.
4. Update docs/source plan and bounded smoke to exercise both modes and legacy compatibility.
Budget: <=120 seconds per CPU command, <=10 minutes total test execution, <=6 supplied-mesh reads; no solver/GPU/CFD or expensive execution.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented approved power-law follow-up; full exact handoff and changed paths: docs/verification.md TASK-031, formula/schema/commands: docs/mesh-bins.md. Configurable edge_function layers/power_law with explicit bins_per_side/exponent; omitted-setting legacy behavior preserved. Recommended example now N=14,p=1.25 and output artifacts/level1-power-law-bins.json. Existing artifacts/level1-bins.json unchanged. Closed boundary v2 serializes power-law parameters/count rule; layer boundary v1 and its identities unchanged. Top artifact remains v1 with independent boundary version. Widths strictly increase and actual counts never increase from either wall through the full shared central bin, including read/reuse; invalid choices fail before output. No fitting/snapping/edge movement or scientific override layer.
Verification: baseline 179 passed in 2.41s. Test-first analytic API and CLI/schema failures reproduced before implementation. Final .venv/bin/python -B -m pytest -q -p no:cacheprovider => 221 passed in 1.91s; pip check passed. bash scripts/check_isolation.sh > /tmp/channel-sgs-task31-isolation.log 2>&1 => exit0, clean wheel/offline installation/221 tests in 1.47s on Python3.11.5, dependency and CLI checks passed with references/solver/checkout hidden; local Python3.13.13, pytest9.1.1, build setuptools84.2.1. All source/new-file whitespace/import/symlink checks passed.
.venv/bin/python -B scripts/check_mesh_bins.py => PASS: power-law construct/validate/reuse/validate plus legacy construction. 133120 cells, 29bins (14/1/14), 2048 central cells; inward counts [8192]*6+[2048]*9 on each side; widths strictly increase/counts non-increase; all 47 original layers unsplit; total volume34.176414306856884. Power boundary sha256:2cdbea2c9113ecad9abbb969f98de4d9d54bee51d577a006d42e2e9c907ad38a; constructed mapping sha256:a45ad2b05fc9a27212874fffe16dfafd1a26749f358c920b187d032660bfd15e. Legacy boundary/mapping hashes match Task3 exactly. An additional read-only associated-mesh check validated the existing user47-bin artifact with unchanged identity/size/mtime. All four example TOMLs load. Six supplied-mesh reads total within budget; all new outputs/configs temporary.
Implemented/CPU/supplied-mesh verified: in-scope feature and compatibility. Long-run verified:none; blocked in-scope:none. No solver/GPU/CFD, physical validity, running-solver ID guarantees or later milestone gates claimed. No deferred long run needed; expensive future execution needs explicit approval and owning-task handoff. Backlog remote refresh unavailable (host SSH credentials); local CLI updates succeeded; no project Backlog settings changed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added configurable power-law bin edges alongside legacy layers, with strict width and non-increasing-count checks, versioned saved definitions, reports, examples and documentation. Recommended N=14/p=1.25 produces 29 bins with 133120 cells, 2048 central cells and verified count plateaus. 221 local tests and 221 isolated clean-wheel tests pass; supplied-mesh construct/validate/reuse/validate and legacy identity compatibility pass. Existing user artifacts untouched; no GPU/solver runs. Exact commands/results and contracts: docs/verification.md and docs/mesh-bins.md.
<!-- SECTION:FINAL_SUMMARY:END -->
