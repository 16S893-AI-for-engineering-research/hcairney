---
id: TASK-51
title: Implement discrete zero-integral manufactured forcing artifacts
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-21 03:46'
labels: []
milestone: m-8
dependencies: []
references:
  - implementation_guide.md
ordinal: 51000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.5; 5.3; 7 Phase 7b. User-approved design clarification: configurable smooth-mode forcing, standalone TOML generation, and signed-stress fields.

Purpose
Generate reproducible prescribed acceleration fields that diversify converged velocity profiles. Later tuning should target velocity variation, not matching forcing amplitudes themselves. LES examples will be imported later; the meaningful comparison statistics remain to be selected. These are manufactured differences between steady mean profiles, not time-resolved turbulent fluctuations or actor-controlled sources.

Generation design
Implement a Python forcing module and standalone TOML-driven generation entry point, following existing RL configuration conventions without requiring a full RL experiment. Reference the physical case and mesh explicitly, preferably through an existing case configuration rather than duplicated physical values.
Use g_j(y) = sum_k [a_jk*sin(k*pi*y/h) + b_jk*cos(k*pi*y/h)], with configurable positive integer mode numbers and separate sine/cosine amplitudes. Impose no endpoint restrictions. Mode selection and per-mode amplitudes define spatial scales/smoothness; no separate abstract smoothness parameter is required initially.
Support explicit coefficients for deterministic fixtures and independent zero-mean Gaussian or bounded-uniform coefficient draws. All coefficient amplitudes are dimensionless relative to pressure acceleration G: for Gaussian sampling a_jk = G*sigma_k*z_jk, z_jk ~ N(0,1); uniform amplitudes denote half-ranges. Zero scale disables a component. Amplitudes describe coefficients before projection, not final field RMS or velocity spread. Do not normalize realizations afterward.
Compute cell averages analytically and subtract their cell-width-weighted mean. This projection is mandatory, not a configurable switch. Use a dedicated forcing RNG independent of model initialization, exploration, replay and randomized initial guesses.

Signed stress and failure policy
Compute the cumulative stress implied by the corrected cell averages, T_j(y) = G*(h-y) + integral_y^h f_j(eta) d eta, and record its minimum. Locally negative stress is allowed and must not trigger field rejection. This explicitly replaces the original nonnegative-stress restriction for TASK-51; it does not authorize use of an unsigned reference for such fields.
Reject invalid configuration and nonfinite generated values. Check zero integral with a documented scale-aware binary64 tolerance. Do not silently clip, rescale, redraw or reduce amplitudes. Record enough mode/mesh information for later resolution assessment; do not invent a production resolution cutoff here. Solver convergence failure is distinct from invalid field generation.

Artifacts and ownership
Save JSON metadata plus NPZ arrays, the original TOML and resolved configuration. Include schema/generator versions, mesh identity/hash, basis convention, distributions and amplitude settings, actual coefficients, seed and RNG state/provenance, actual corrected cell-average arrays, field hashes, weighted integral, RMS, maximum absolute forcing and minimum cumulative stress. Store units and conventions explicitly. Each realization owns its data; mutation/replacement/reset must not leak between realizations. Saved fields, rather than regeneration during training, define the exact ensemble used by later consumers.

Task boundaries and remaining decisions
TASK-51 owns generation, analytic projection, characterization, storage and ownership tests. TASK-52 owns prescribed-array solver/binding support, signed reference inversion of nu*s + ell^2*abs(s)*s = T, reverse-shear solution tests, forced momentum/energy diagnostics and unforced parity. Its solver interface should accept an owned finite mesh-sized cell-average array, use None for zero forcing, and explicitly reset forcing for each solve. Until signed support is verified, unsigned-reference consumers must reject unsupported fields rather than calculate an incorrect reference.
TASK-53 owns evidence-based selection of production mode content, amplitudes, ensemble sizes and separate fixed training/final-test ensembles. Its selection protocol should assess signed-stress cases rather than impose nonnegative stress. No production forcing distribution or LES matching metric is frozen here. Detailed updates to TASK-52/TASK-53 and reconciliation of the guide's initial nonnegative-stress restriction remain follow-through work; this edit changes TASK-51 only.
Development may proceed in parallel with TASK-49/TASK-50 on another machine; TASK-50 is no longer a prerequisite for TASK-51. This does not replace the unforced-study evidence needed for later production study decisions. Focused tests establish implementation correctness, not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Standalone versioned TOML configuration drives generation without a full RL experiment; it explicitly identifies the case/mesh, seed, realization count, basis, enabled modes and coefficient settings. Strict validation rejects unknown keys, duplicate/invalid modes, nonfinite values, negative scales and incompatible settings.
- [ ] #2 Sine/cosine generation uses k*pi*y/h with no endpoint restrictions; explicit coefficients and independent zero-mean Gaussian/bounded-uniform draws are supported. Scales are relative to G (Gaussian standard deviation or uniform half-range), applied before projection; zero scales disable components and no per-realization normalization occurs.
- [ ] #3 Analytic cell averages followed by mandatory cell-width-weighted mean subtraction produce zero discrete forcing integral within a documented scale-aware floating-point tolerance on uniform and stretched meshes, including the zero-field case.
- [ ] #4 Cumulative stress is computed consistently from corrected cell averages and its minimum is saved; fixtures with locally negative stress are accepted and characterized correctly rather than rejected or passed to an unsupported unsigned reference.
- [ ] #5 Generation uses an independent forcing RNG with saved seed/state provenance. Reproduction from the same resolved settings/state and save/load round trips preserve actual coefficients and fields; modifying, replacing or resetting one realization cannot alter another.
- [ ] #6 JSON metadata and NPZ arrays persist original TOML, resolved settings, schema/generator versions, mesh identity/hash, basis and distribution conventions, units, sampled coefficients, corrected fields and hashes, weighted integral, RMS, maximum absolute forcing and minimum cumulative stress. Stored mode/mesh information permits later resolution assessment.
- [ ] #7 Invalid inputs and nonfinite outputs fail explicitly. Generation never silently clips, rescales, retries draws or reduces amplitudes; field validity is distinguished from downstream solver convergence and no arbitrary production mode-resolution cutoff is introduced.
- [ ] #8 A documented generation entry point produces reloadable fixed ensemble artifacts from example TOML files; later consumers can use saved arrays without re-running generation or consuming learner RNG streams. Examples cover deterministic coefficients and sampled ensembles without declaring production settings.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests cover strict TOML validation, sampling conventions, analytic averages, uniform/stretched-grid projection and zero forcing, cumulative signed stress, RNG independence/reproduction, persistence/hashes and realization isolation; commands and results are recorded.
- [ ] #2 User documentation and example TOML files explain basis/units, Gaussian standard deviation versus uniform half-range, mandatory projection, artifact layout, generation/reload usage and the distinction between coefficient amplitude and resulting velocity spread.
- [ ] #3 Task handoff/documentation records the TASK-52 signed-reference and solver-interface responsibilities and TASK-53 tuning responsibilities, including the agreed replacement of the initial nonnegative-stress restriction; no unsigned-reference compatibility or physical validation is claimed.
- [ ] #4 Implementation notes identify the final configuration/artifact schema, numerical tolerance policy, any remaining limitations and verification evidence; production amplitudes, mode spectrum, ensemble sizes and LES comparison statistics remain explicitly unfrozen.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a standalone version-1 forcing TOML resolver referencing an existing numerical case (physics/grid), with strict coefficient validation and no solver dependency.
2. Implement analytic cell averages, mandatory weighted projection, signed face stress, independent PCG64 sampling and owned realization arrays.
3. Persist and validate fixed JSON/NPZ artifacts plus original/resolved inputs and RNG provenance; add CLI examples and consumer documentation.
4. Verify focused numerical, configuration, RNG, ownership and artifact tests, run relevant regressions, and record evidence and task-52/task-53 boundaries.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved removing the TASK-50 dependency so milestone 8 development can proceed in parallel with TASK-49 and TASK-50 work on another machine. This permits development of the forcing infrastructure; it does not freeze production forcing settings or replace the unforced-study evidence needed for later study decisions. This supersedes the earlier description's instruction to preserve the TASK-50 dependency.
<!-- SECTION:NOTES:END -->
