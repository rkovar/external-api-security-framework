# Changelog

## v1.3 — 17 December 2026

- Added four MFA-for-API pattern cards: P-19 The factor that lives with the workload; P-20 The MFA that stops at the login page; P-21 The phishing that MFA does not stop; P-22 The push prompt that never stops. The catalogue now has 22 patterns.
- Added `patterns/MFA-api-access.md`: a crosswalk of the 14 MFA anti-patterns to cards, the five claims C1 to C5, a wrong-pattern/right-pattern table and a standards-separation table. Seven of the 14 anti-patterns map to existing cards (P-02, P-03, P-14, P-15); no new control was needed.
- Added 20 sources (R30 to R49): NIST SP 800-63B-4, RFCs 9470, 6749, 6750 and 8252, CISA phishing-resistant MFA guidance, Microsoft research and documentation, AWS IAM documentation, Huntress, Uber's incident statement, GitGuardian and SC Media. Reused existing RFC 9700 (R26), ASVS 5.0 (R14) and OWASP API Top 10 (R13). Source count: 49.
- No change to the 82 controls or the maturity split. The MFA cards map to existing controls API-02.4, API-03.1 to API-03.8, API-09.4, API-09.5, API-10.5 and API-12.6.
- Verification labels: P-19 is Partial/Partial; P-20 and P-21 are None/Partial; P-22 is None/None. Across 22 patterns, four are directly scan-verifiable, seven partially and 11 not at all; eight are directly testable by an ARTEX-class red team.
- Expanded the grading definitions for this version: grade A now includes official government guidance (CISA), and grade B now includes first-party vendor research and vendor documentation (Microsoft Learn, AWS documentation, Huntress, GitGuardian) as well as incident reporting. All facts in the new cards trace to A or B sources; SC Media (C) is used for a publication date only.
- Updated the pattern index, the FRAMEWORK.md pattern catalogue, the verification-methods table, the README numbers and the methodology.
- FRAMEWORK.md and the cards are generated files in this repository. The edits were made in the same form the generator produces. If the generator lives elsewhere, the pattern data and reference register must be updated there before the next rebuild.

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
