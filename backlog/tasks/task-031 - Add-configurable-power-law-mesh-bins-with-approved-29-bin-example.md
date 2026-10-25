---
id: TASK-031
title: Add configurable power-law mesh bins with approved 29-bin example
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-25 03:59'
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
- [ ] #1 Closed TOML selects layers or power_law and validates configurable bins_per_side/exponent; the recommended example uses 14 and 1.25 without changing omitted-setting legacy behavior.
- [ ] #2 Power-law construction produces mirrored edges with one shared central bin and explicit symmetric physical bounds, increasing widths and non-increasing counts from each wall including centre; rejects invalid parameters, empty bins and violated count constraints.
- [ ] #3 Versioned definitions serialize the selected function, parameters and validation rules; old mappings remain readable with unchanged identities; new read/reuse validates saved definitions without moving edges.
- [ ] #4 Small CPU fixtures cover numerical formula, symmetry/centre, endpoints, invalid configuration/artifacts, reuse and constraint failures; bounded supplied-mesh smoke confirms 133120 cells, 29 bins, 14/1/14 regions, 2048 central cells, widths/count ordering and valid totals.
- [ ] #5 Update standalone construct/reuse/validate examples and source plan/docs with exact formula, count plateau meaning, compatibility, failure handling and reproducible commands; record results and no solver/GPU claims.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect existing implementation/handoff and run baseline tests.
2. Test-first add power-law construction and independently versioned boundary definition, preserving layer mapping identities and exact-edge rules.
3. Extend closed TOML and CLI reports/examples; validate monotonic counts and strictly increasing widths without adjusting edges.
4. Update docs/source plan and bounded smoke to exercise both modes and legacy compatibility.
Budget: <=120 seconds per CPU command, <=10 minutes total test execution, <=6 supplied-mesh reads; no solver/GPU/CFD or expensive execution.
<!-- SECTION:PLAN:END -->
