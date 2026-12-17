## Methodology

This section describes how the framework was built, what it rests on, and what it does not claim. It exists because a control matrix without a stated method is a list of opinions with citations attached.

### Source selection

Three classes of source were used. Primary regulatory text was read directly: the HKMA circulars of 2 June and 15 October 2026, the PCICSO Code of Practice and the 2018 Open API Framework [R1][R2][R3][R4]. Standards were read at the document level, not through summaries: NIST SP 800-228 and SP 800-53r5, the OWASP API Security Top 10 and ASVS 5.0, CIS Controls v8.1 and the CIS API Security Guide, PCI DSS 4.0.1, ISO/IEC 27001:2022 and the FAPI 2.0 Security Profile [R10][R11][R13][R14][R17][R18][R19][R20][R21].

Incident evidence came from first-party reporting: the FBI FLASH on ARTEX, CrowdStrike's and Google Threat Intelligence's analyses of the South Korean intrusions, and the CSA Labs research note [R6][R7][R8][R9]. Secondary legal analysis was used only to interpret the regulatory posture, and is labelled as such [R29].

The v1.3 MFA-for-API additions use NIST SP 800-63B-4, CISA guidance and OAuth RFCs as primary sources, and Microsoft, AWS and Huntress documentation and incident reporting as first-party evidence [R30][R31][R32][R33][R34][R35][R36][R37][R38][R39][R40][R41][R42][R43][R44][R45][R46][R47][R48]. Microsoft's MFA effectiveness study is observational and its population already used MFA; the card states the failure rates it reports without treating them as a controlled comparison [R36]. GitGuardian's secrets-sprawl figures are vendor-reported scan data from public repositories, so they are used as a lower bound [R48]. SC Media is used for a publication date only [R49].

Sources were excluded if they were unattributed, undated, marketing material, or repeated a claim without a traceable origin. The evidence cut-off for v1.3 is 17 December 2026. The MFA-for-API sources were reviewed on 17 December 2026. Anything published after that date is out of scope for this version.

### Evidence grading

| Grade | Source type | Use in this framework |
|---|---|---|
| A | Primary regulatory text, official government guidance, standards documents, RFCs | Normative control requirements and anchors |
| B | First-party reporting: incident reporting, vendor research and vendor documentation (FBI, vendor incident response, Microsoft Learn, AWS documentation) | Threat behaviour, exploited weaknesses, real-world examples, vendor design limits |
| C | Secondary analysis, legal commentary, press | Interpretation only; never the sole basis for a control |

Every factual claim in a pattern card traces to an A or B source. Where a statement is a design judgement rather than a sourced fact, it is written as a recommendation ("should", "the recommendation is"), not as a finding.

### Derivation logic

The framework was derived in one direction: threat behaviour, then failure mode, then control, then test, then evidence. The threat behaviour came from the ARTEX reporting and the OWASP taxonomy. The failure modes became the 22 patterns. The controls came from the standards, not from invention; where a standard did not cover an observed weakness, the control was extended and the change recorded.

One such extension is API-03.1. The register originally covered OAuth 2.1 and FAPI 2.0 but had no requirement for SAML assertion validation, even though unsigned SAML assertions are on the FBI's list of exploited weaknesses [R6]. The control statement was extended to cover signature validation, audience and recipient checks, and replay protection, with the OWASP SAML Security Cheat Sheet as the anchor [R27]. The change is recorded in the changelog.

### Standards conflict resolution

Standards overlap and occasionally disagree. The resolutions used here are:

- **OAuth 2.1 is still an IETF draft.** The final FAPI 2.0 Security Profile is used as the normative profile for high-risk delegated access, with RFC 9700 as the current OAuth security baseline [R21][R26].
- **PCI DSS applies only where cardholder data is in scope.** It is used as a conditional overlay, not as a general API standard.
- **NIST SP 800-228 is the technical structure; SP 800-53r5 is the control catalogue; SP 800-207 supplies the zero trust rationale** [R10][R11][R12]. They are layered, not treated as alternatives.
- **CIS Controls v8.1 supersedes v8.** Only v8.1 numbering is used [R17].
- **Where standards differ on a threshold, the stricter value is adopted.** Token lifetime is the clearest case: 15 minutes for high-risk scopes, even where a standard permits longer.

### Verification methods

Five methods are used across the pattern catalogue. Each proves a different kind of claim, and no single method covers the estate.

| Method | What it proves | Typical instruments | Patterns where it is primary |
|---|---|---|---|
| Scan | Exposure, configuration, known vulnerabilities and some injection classes | External ASM, authenticated DAST, CIS and STIG policy audit | P-01, P-06, P-07, P-11 |
| Automated test | Code behaviour under controlled conditions: authorization, token lifetime, schema | CI authorization tests, protocol tests, fuzzers | P-02, P-03, P-05, P-12, P-13, P-17, P-19, P-20 |
| Manual review | Design, configuration and governance artefacts | Architecture review, configuration review, register sampling | P-08, P-15, P-18, P-19, P-20, P-21, P-22 |
| Attestation | Vendor and third-party claims | SOC 2 Type II, ISO 27001, penetration test summary, SBOM and VEX | P-08 (vendor half) |
| Exercise | Detection, containment and response under realistic attack | ARTEX-class red team, purple team, tabletop | P-10, P-14, P-16 |

**What external scanning can evidence.** A Tenable-class stack is genuinely good at four things: attack surface discovery, configuration compliance, known-vulnerability matching and a slice of authenticated DAST. It supports the inventory and configuration controls directly, and for commercial off-the-shelf software it is often the only independent evidence available. It cannot see authorization semantics, token behaviour, business logic, detection or supply chain. Across the 22 patterns, four are directly scan-verifiable, seven partially and 11 not at all. Across the 82 controls, roughly 15 get meaningful scanner evidence and fewer than 10 can be closed by a scanner alone. Those figures are estimates; they are the reason the verification label is per pattern rather than a single programme-wide claim.

**How to use ARTEX-class tooling.** It is an adversarial test harness, not a scanner. Run it only under written rules of engagement, with an explicit scope file, test accounts, time limits, data-handling rules and a stop condition. It is useful for four things: discovering endpoints that are not in the register, testing object authorization with two accounts in different tenants, acting as a purple-team trigger to measure detection and containment, and testing whether the penetration-test scope actually covers the periphery. It cannot judge business impact, it cannot test controls outside its scope, and its output needs human interpretation. ARTEX was removed from its public repository in October 2026; use a maintained fork and verify its provenance before running it in a bank environment.

**Labels.** *Direct* means the method can produce primary evidence for that pattern. *Partial* means it produces supporting evidence or finds symptoms, not the control itself. *None* means it cannot see the control, and a clean result from that method is not evidence.

### Commercial off-the-shelf software

For COTS the unit of assurance is the deployment, not the source. The institution cannot test the vendor's code, so the evidence comes from four places: configuration against a hardening benchmark, version and patch level against vendor advisories, the integration configuration (SSO, OAuth scopes, API keys), and the vendor's attestations. The vendor assurance checklist in `cots/vendor-assurance-checklist.md` covers these.

The pattern cards remain written for bespoke code. For COTS, read the test column as a configuration check, and apply the two-account authorization tests only to the integration points the institution controls. A vendor appliance that passes its CIS benchmark can still be integrated with a wildcard redirect URI or an unsigned assertion; that is where the institution's risk sits, and it is not visible in the vendor's own assurance report.

### Limitations

The framework has no access to the institution's estate. The current-state column in the register is blank by design; the assessment is the institution's to make. Incident details are drawn from public reporting, and attributions are the reporters', not this document's. Control statements are design requirements, not a compliance attestation, and a green control matrix is not evidence that the control operates.

The threat picture is moving. ARTEX was removed from its repository in October 2026, but forks and derivatives remain, and the techniques are not novel [R8]. The framework should be reviewed quarterly and after any material change to HKMA guidance or the external attack surface.

### Maintenance

The register and the pattern catalogue are the editable sources. The narrative, the pattern cards and the full document are generated from them, so a change to a control statement propagates to every view. The review cycle is quarterly. Each review records what changed, why, and which sources were added or retired.
