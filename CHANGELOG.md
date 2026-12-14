# Changelog

## v1.2 — 14 December 2026

- Added the API triage checklist: ten checks, red/amber/green, about 30 minutes per API, written as an assessment overlay on existing internal standards rather than a new standard. Added an empty CSV template.
- Added the operating model: decision rights, proposed domain owners and the application manifest schema. Manifest data is pending the tooling goal and is not invented here.
- Added the commercial off-the-shelf section to the methodology and a vendor assurance checklist covering deployment, integration and attestation.
- Added the two-page regulator summary as a separate, completion-ready file.
- Added the year-one deferral statement to the implementation sequence: Advanced controls only where justified, full assessment only for high-risk APIs.

## v1.1 — 14 December 2026

- Added a verification block to every pattern card: what external scanning (Tenable-class) can evidence, what an ARTEX-class red team can test, and the non-scan evidence for the rest.
- Added external scan and ARTEX columns to the pattern index, using Direct, Partial and None labels.
- Added the verification-methods section to the methodology, including the estimate that four of the 18 patterns are directly scan-verifiable and eight are directly testable by an ARTEX-class red team.

## v1.0 — 14 December 2026

Initial repository.

- 82 controls across 12 domains: 50 Baseline, 25 Intermediate, 7 Advanced.
- 18 patterns, each mapped to controls in the register.
- 29 numbered sources with evidence grading.
- Assessment workbook with current-state, gap, target-date and notes columns.
- Figure 1 as Mermaid source and PNG.

### Changes during drafting

- **API-03.1 extended.** The original control covered OAuth 2.1 and FAPI 2.0 but had no requirement for SAML assertion validation, even though unsigned SAML assertions are on the FBI's list of ARTEX-exploited weaknesses. The statement now requires signature validation, audience and recipient checks, time bounds and replay protection. Anchored to the OWASP SAML Security Cheat Sheet and ASVS 5.0 V10. No change to the control count or maturity split.
- **Pattern catalogue granularity.** The first draft mapped one pattern per control. It was replaced with 18 failure-mode patterns, each covering several controls, because a 1:1 mapping reproduces the compliance matrix rather than describing how the estate actually fails.
