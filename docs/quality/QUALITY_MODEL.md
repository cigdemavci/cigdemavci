# Research Lab profile — Quality model

**Version:** 1.0 · **Date:** 2026-12-24 · **Status:** proposed quality baseline · **Overall acceptance:** NOT_EVALUATED

**Source snapshot:** `cigdemavci/cigdemavci@99a709e140ea544f83be1201cf1950e440c389ab`. No code tests were executed for this model authoring task; existing tests/evidence are identified separately below.

## 1. Scope and maturity

Public bilingual laboratory profile and navigation documentation. The evaluated product is the profile content and its links; service availability, runtime latency, research-result validity and process capability are outside this document’s direct acceptance scope.

## 2. Model and decision rule

Quality attribute (QA) → measurable quality constraint (QC) → source requirement or declared new quality requirement → verification method (V) → recorded evidence → acceptance decision. The model is tailored with reference to [ISO/IEC 25010:2023](https://www.iso.org/standard/25010) and the context-specific measurement principle described in [ISO/IEC 25023:2016](https://www.iso.org/standard/35747.html). This is not a standards-conformance claim.

A critical applicable constraint cannot be averaged away. Acceptance requires every applicable hard constraint to pass with revision-specific evidence; unresolved critical or calibration-dependent constraints keep acceptance pending. A non-applicable constraint requires a recorded rationale and owner decision. New thresholds are proposals until accepted; existing-source thresholds preserve their source status and do not become measured results.

Provenance values: **EXISTING_SOURCE** = retained source rule; **PROPOSED** = new reviewable criterion; **CALIBRATION_REQUIRED** = workload/budget decision still needed. CLARIFICATION/CONFLICT flags block unqualified acceptance of the affected requirement. **Every QC below is currently NOT_EVALUATED for this quality-baseline revision.**

## 3. Quality attributes

| QA ID | Quality attribute | Project rationale | Criticality |
|---|---|---|---|
| PROFILE-QA-01 | Information correctness | People, roles, project status and capability claims need an attributable source. | Critical |
| PROFILE-QA-02 | Consistency | Turkish and English versions must communicate the same material facts. | High |
| PROFILE-QA-03 | Usability and accessibility | Students should reach the intended handbook, project entry and demonstrator clearly. | High |
| PROFILE-QA-04 | Privacy and access clarity | Public navigation must not disclose private source content or misstate access. | Critical |
| PROFILE-QA-05 | Maintainability | Source, date and owner review should make profile updates traceable. | High |

## 4. Quality constraints and traceability

| QC ID / QA links | Source requirement / scope | Measure and unit | Acceptance rule / operating profile | Threshold provenance | Verification / responsible role |
|---|---|---|---|---|---|
| PROFILE-QC-01<br>PROFILE-QA-01 | README.md and README.en.md factual claims | Unsupported material claims; count | 0 materially unsupported role, deployment, result or approval claims at publication; each changed claim has a source and review date. | PROPOSED | PROFILE-V01 / Technical owner + quality reviewer |
| PROFILE-QC-02<br>PROFILE-QA-02 | TR/EN profile equivalence | Material bilingual mismatches; count | 0 mismatches in active project names, onboarding steps, access labels and status; omissions or language-specific examples are explicitly intentional. | PROPOSED | PROFILE-V02 / Technical owner + quality reviewer |
| PROFILE-QC-03<br>PROFILE-QA-03 | Student entry/navigation | Broken local links and ambiguous primary entry points; count | 0 broken repository-relative links in the profile; primary onboarding links have a unique purpose and the linked title matches that purpose. | PROPOSED | PROFILE-V03 / Technical owner + quality reviewer |
| PROFILE-QC-04<br>PROFILE-QA-04 | Public/private project navigation | Disclosed confidential records or misleading access labels; count | 0 credentials, student/patient records or private technical extracts in the public profile; a private link is labeled as requiring repository access. | PROPOSED | PROFILE-V04 / Technical owner + quality reviewer |
| PROFILE-QC-05<br>PROFILE-QA-05 | Profile change management | Changes with traceable review / material changes; fraction | 100% of material changes record source and review context in their PR; source age is reviewed when a role, project status or target URL changes. | PROPOSED | PROFILE-V05 / Technical owner + quality reviewer |

## 5. Verification plan and observed evidence

EXISTING_TEST or EXISTING_METHOD means that a source artefact was observed. It does not mean that it ran successfully. PLANNED identifiers designate work to implement or execute; they are not links to nonexistent test files.

| Verification ID | Method and expected record | Availability / execution state |
|---|---|---|
| PROFILE-V01 | PLANNED source-backed content review by the profile owner; a link alone does not establish current project capability. | PLANNED |
| PROFILE-V02 | PLANNED side-by-side TR/EN fact matrix; compare facts, not identical wording. | PLANNED |
| PROFILE-V03 | PLANNED local-path check and permitted URL navigation review; authentication-required links are not treated as public failures. | PLANNED |
| PROFILE-V04 | PLANNED public-content and access-label inspection using only approved public material. | PLANNED |
| PROFILE-V05 | PLANNED PR review checklist for changed claims and dependencies. | PLANNED |

## 6. Measurement, ownership and acceptance

The technical owner prepares the scenario/workload manifest and implements planned checks. A quality reviewer checks the oracle, coverage of relevant failures and evidence. The project owner accepts the exact baseline, any justified non-applicability and residual limitations. These are required roles, not new appointments of named people.

Each result record must contain: QC ID, source commit, test/method version, workload/fixture identifiers, environment and units, threshold with its origin/approval reference, observed value, PASS/FAIL/NOT_EVALUATED, evidence link, run time and reviewer decision. A proposal or empty evidence field cannot produce PASS.

For each CAL item, the responsible owner first fixes the measurement boundary and representative workload, records baseline measurements and variation, then proposes the threshold and obtains a revision-bound decision before the relevant reuse, release, study-result or support gate. Until then the affected performance/quality claim stays pending.

Review triggers: requirements or interface change, dependency/runtime change, new target environment, modified data/scenario scope, a failed constraint, or reuse in another project. Preserve previous evidence with its original commit; do not overwrite historical results.

## 7. Trade-offs, gaps and limits

- No weighted numerical profile score is useful here. A privacy leak or incorrect approval claim is blocking even when all links work.
- The model is limited to the public profile. Linked projects retain their own quality models and acceptance authority.
- No new affiliation, role or contact details are introduced by this change.

## 8. Source baseline

- [README.md](https://github.com/cigdemavci/cigdemavci/blob/99a709e140ea544f83be1201cf1950e440c389ab/README.md)
- [README.en.md](https://github.com/cigdemavci/cigdemavci/blob/99a709e140ea544f83be1201cf1950e440c389ab/README.en.md)

## 9. Change record

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-24 | Added project-specific attributes, constraints, provenance, verification mapping and acceptance state; source implementation and historical results retained. |
