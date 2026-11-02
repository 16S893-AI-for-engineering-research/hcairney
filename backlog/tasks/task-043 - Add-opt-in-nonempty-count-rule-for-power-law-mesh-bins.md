---
id: TASK-043
title: Add opt-in nonempty count rule for power-law mesh bins
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-02 19:38'
updated_date: '2026-11-02 19:45'
labels: []
dependencies:
  - TASK-031
references:
  - src/channel_sgs/mesh_bins.py
  - src/channel_sgs/mesh_workflow.py
  - src/channel_sgs/config.py
  - tests/test_power_bins.py
  - docs/mesh-bins.md
type: feature
ordinal: 46000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user wants to support coarser power-law mappings on the unchanged level1 mesh without requiring cell counts to decrease toward the centre. With five bins per side, one shared central bin and exponent 1.25, the geometric layout is valid but the existing count-order check rejects it. The observed signed-y counts are [20480, 22528, 10240, 6144, 4096, 6144, 4096, 6144, 10240, 22528, 20480], covering 133120 cells. Relaxing only count ordering enables this layout while preserving the current formula and other safety checks.

Scope is implementation, automated CPU testing and accompanying functionality documentation only. Existing strict mappings must retain their meaning and identities. Do not create a new precursor run configuration, prepare a persistent run, generate production mapping artifacts, modify existing user artifacts, or launch solver/GPU/CFD runs. Supplied-mesh checks must use temporary outputs. The central bin remains a geometric interval and need not contain only the centreline layer. Changes to bin weighting, actor execution, the solver, or physical-model validation are outside scope.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Power-law construction accepts an explicit mesh_bins.count_rule = "nonempty" option; omitting the setting retains the existing non-increasing-from-each-wall-through-shared-central-bin rule. Only the existing strict rule and nonempty are accepted; invalid types/values and nondefault use with layer construction are rejected.
- [ ] #2 Under nonempty, increases in cell counts are allowed, but every bin must remain populated. Both rules retain the existing power-law formula, symmetric explicit walls, strictly increasing inward widths including the full central bin, endpoint assignment, complete unique cell coverage, valid coordinates/volumes, and identity/statistics checks.
- [ ] #3 The saved mapping records the selected rule in its hashed boundary definition. Relaxed definitions use a new boundary version rather than reinterpreting version 2. Existing layer version 1 and strict power-law version 2 mappings remain readable with unchanged definitions, boundary identities, mapping identities and strict behaviour; default strict construction remains compatible.
- [ ] #4 Construct, read, validate and reuse consistently enforce the saved rule. Reuse preserves saved edges, rule and boundary identity and rejects empty target bins under either rule. Configuration cannot override a saved rule during reuse/validation; nondefault construction-only rule settings are rejected there.
- [ ] #5 CLI reports identify the effective saved count rule and continue computing actual counts_nonincreasing_toward_centre. A relaxed mapping with increasing counts succeeds while reporting false; diagnostics never pretend that ordering passed.
- [ ] #6 Small automated CPU fixtures cover default strict rejection versus relaxed acceptance for the same population, count increases on either side and into the shared central bin, empty-bin rejection, retained geometry/coverage checks, invalid configuration, malformed/version-inconsistent artifacts, read/write validation, and reuse under both rules. Existing compatibility and CLI tests continue to pass.
- [ ] #7 A bounded supplied-mesh CPU check using temporary outputs verifies N=5, p=1.25 and nonempty construct/validate/reuse behaviour: 133120 cells, 11 bins with 5/1/5 labels, expected signed-y counts, increasing inward widths and false count-order diagnostic. Existing 29-bin strict and 47-bin legacy identity regressions remain covered without modifying retained artifacts.
- [ ] #8 CPU-only integration coverage demonstrates that an accepted relaxed mapping passes downstream scoring/collection preparation and precursor preparation with compatible mesh/reference/actor fixture inputs. The chosen rule survives saved-artifact validation; no scorer, actor or solver behaviour change is required.
- [ ] #9 Document the setting, unchanged strict default, saved-rule/version compatibility, diagnostic meaning and temporary test commands. State that relaxed count ordering changes neither weighting formulas nor physical-validity claims, and keep production precursor configuration/artifact creation out of this task.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add focused failing CPU tests for opt-in nonempty construction and saved-rule enforcement.
2. Extend configuration and boundary versioning (v3 only for nonempty), preserving strict v2 and layer v1 definitions and identities; report the saved rule.
3. Cover malformed artifacts, reuse, retained safety checks, CLI workflows and downstream collection/precursor preparation with temporary fixtures.
4. Extend the bounded supplied-mesh smoke check for N=5, p=1.25 and strict/legacy identity regressions, using temporary outputs only.
5. Document compatibility, diagnostics, weighting limits and test commands; run CPU regressions and record evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented nonempty boundary v3 with unchanged strict v2 and layer v1 definitions. Initial focused baseline: 151 passed; new acceptance tests first failed on missing count_rule argument, then passed after implementation. Supplied-mesh temporary smoke passed: 133120 cells, 11 bins, expected counts, increasing widths and false ordering diagnostic; pinned 29-bin strict and 47-bin legacy identities unchanged. Broader CPU run: 513 passed, 14 existing live-run tests blocked by host sqlite/libstdc++ CXXABI_1.3.15 loading mismatch; investigating test-environment-only invocation, not changing unrelated code.
<!-- SECTION:NOTES:END -->
