---
id: TASK-092
title: Add offline artifacts for nonuniform CMA search initialization
status: To Do
assignee: []
created_date: '2026-11-12 18:37'
labels: []
dependencies: []
documentation:
  - docs/implement_cma_search_initialization.md
type: feature
ordinal: 89000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA currently starts with a single parameter search scale. Users need to compare magnitude-based and fixed-state actor-sensitivity approaches without repeating precursor simulations or performing analysis during training. Preserve a reusable, traceable reconstructed-input artifact per case and a separate actor-specific scale artifact. The agreed scope and implementation reference are in docs/implement_cma_search_initialization.md; implementation has not started.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Offline reconstruction produces a validated reusable pi5/pi10 input artifact from existing LOCAL_ACTOR exports, preserving source precision, identities, cell/time traceability and uniform cell/time weighting.
- [ ] #2 An offline TOML selects the input artifact, analysis actor, magnitude or sensitivity method, validated settings and explicit output path; training performs none of this analysis.
- [ ] #3 Magnitude analysis uses floored per-layer RMS weight scales and separate per-bias RMS weighted-input scales; the alternative bias perturbation-matching rule is documented as deferred.
- [ ] #4 Sensitivity analysis adjusts the magnitude baseline using raw-output gradients for baseline-scaled parameter changes, bounds adjustments, and records seeded finite-perturbation checks and their overall sizes.
- [ ] #5 Immutable versioned scale artifacts contain positive finite RMS-1 scales, canonical parameter order, exact analysis-actor identity, source identities, settings, normalization factor and diagnostic summaries; incompatible or malformed inputs fail clearly.
- [ ] #6 Fresh CMA training can explicitly select a saved scale artifact and applies initial coordinate standard deviations sigma0*d_i; uniform initialization remains the default and incompatible artifacts fail before solver workers start.
- [ ] #7 Campaign records preserve initialization identity and scales; resume restores the existing optimizer without recalculating or reapplying initialization and reproduces subsequent proposals.
- [ ] #8 Automated tests cover reconstruction, formulas and gradients, floors and bounds, artifact round trips and rejection cases, exact CMA coordinate-scale mapping, unchanged uniform behavior and resume; documentation includes offline and training examples and sampling limits.
<!-- AC:END -->
