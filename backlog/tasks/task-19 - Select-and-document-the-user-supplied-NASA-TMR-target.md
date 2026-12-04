---
id: TASK-19
title: Select and document the user-supplied NASA TMR target
status: Done
assignee:
  - '@openai'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 17:58'
labels: []
milestone: m-3
dependencies:
  - TASK-1
references:
  - implementation_guide.md
  - docs/task-19-physical-target.md
  - scripts/check_task19_target.py
ordinal: 19000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.3 D2; 5.3.

User-approved scope: select and document the supplied NASA TMR Re550 mean-velocity target, not implement import or perform physical fitting. The user confirms NASA TMR provenance; centreline y+=546.73907 is the authoritative friction Reynolds number, while Re550 is a nominal label. Adopt h=1 m, G=1 m/s^2, nu=1/546.73907 m^2/s.

Preserve raw files and hashes; document point-profile interpretation, full half-channel coverage, explicit processed wall-zero correction and remaining uncertainty/use-condition limitations. N=64, tanh a=2 is the agreed initial mean-profile fitting mesh, not proof of mesh independence or gradient accuracy.

Agreed closure interpretation: unknown statistical uncertainty in the mean blocks uncertainty-based accuracy claims, not basic import or this documentation task. Missing explicit licence/redistribution conditions remain recorded as unknown; no permission is inferred and further provenance investigation is outside the user-approved scope. TASK-20 owns import, reconstruction, conservative projection, centreline handling, processed hashes and tests. No fitted friction scaling, synthetic substitute or silent wall-law extrapolation is accepted.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 User-selected original data records source/citation, case identifier, use/license conditions, hashes and friction versus bulk Reynolds convention.
- [x] #2 Units, wall/centreline coverage, point versus average representation and uncertainty are documented with consistent h, nu, G and Re_tau.
- [x] #3 Missing information remains an explicit blocker; no fitted friction scaling or silent synthetic substitute is accepted.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Record the approved Re550 target, authoritative centreline Reynolds number, scales, boundary policy and uncertainty limitations.
2. Check raw data and save reproducible hash/coordinate/mesh evidence without implementing task 20.
3. Update D2 and the guide, verify documentation and acceptance criteria, then close task 19.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Recorded the conversation decisions in docs/task-19-physical-target.md, DECISIONS.md (D1/D2), implementation_guide.md and README.md. Raw data unchanged. Selected Re550.prof plus companion .std and supporting READMEs; documented SHA-256 hashes and source citations.

Verification: python3 scripts/check_task19_target.py passes for both 129-row, 17-column files: finite data, ordered/matching coordinates, endpoints, nonnegative reported standard deviations, dimensional scales and printed-coordinate consistency. Maximum coordinate discrepancy is 1.2095333e-05 wall units within the stated rounding tolerance. Independent documentation/hash comparison passes. N64/a2 gives first centre y+=0.64530763765, first width 1.29061527530, four centres below 5 and eleven in [5,30). git diff --check passes. No solver runs or physical-validation claims.

Remaining limitations are explicit: .std is not established uncertainty in the mean; redistribution permission is unverified. These are not silently resolved by closure. TASK-20 must apply and record the tiny wall-value correction, retain centreline data, reject unexpected coverage gaps, and identify each processed projection.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Selected and documented user-confirmed NASA TMR Re550 with authoritative Re_tau=546.73907, consistent dimensional scales, raw hashes/citations, point-profile coverage, explicit wall processing policy and uncertainty/use-condition limitations. Added a reproducible read-only audit; data checks, documented hash comparison and git diff --check pass. Approved N64/tanh a2 only as an initial mean-profile mesh. Import/projection remains TASK-20; uncertainty-based accuracy claims and unverified redistribution permission remain limited as documented.
<!-- SECTION:FINAL_SUMMARY:END -->
