# Changelog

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
