## Methodology

This section describes how the framework was built, what it rests on, and what it does not claim. It exists because a control matrix without a stated method is a list of opinions with citations attached.

### Source selection

Three classes of source were used. Primary regulatory text was read directly: the HKMA circulars of 2 June and 15 October 2026, the PCICSO Code of Practice and the 2018 Open API Framework [R1][R2][R3][R4]. Standards were read at the document level, not through summaries: NIST SP 800-228 and SP 800-53r5, the OWASP API Security Top 10 and ASVS 5.0, CIS Controls v8.1 and the CIS API Security Guide, PCI DSS 4.0.1, ISO/IEC 27001:2022 and the FAPI 2.0 Security Profile [R10][R11][R13][R14][R17][R18][R19][R20][R21].

Incident evidence came from first-party reporting: the FBI FLASH on ARTEX, CrowdStrike's and Google Threat Intelligence's analyses of the South Korean intrusions, and the CSA Labs research note [R6][R7][R8][R9]. Secondary legal analysis was used only to interpret the regulatory posture, and is labelled as such [R29].

Sources were excluded if they were unattributed, undated, marketing material, or repeated a claim without a traceable origin. The evidence cut-off is 14 December 2026. Anything published after that date is out of scope for this version.

### Evidence grading

| Grade | Source type | Use in this framework |
|---|---|---|
| A | Primary regulatory text, standards documents, RFCs | Normative control requirements and anchors |
| B | First-party incident reporting (FBI, vendor incident response) | Threat behaviour, exploited weaknesses, real-world examples |
| C | Secondary analysis, legal commentary, press | Interpretation only; never the sole basis for a control |

Every factual claim in a pattern card traces to an A or B source. Where a statement is a design judgement rather than a sourced fact, it is written as a recommendation ("should", "the recommendation is"), not as a finding.

### Derivation logic

The framework was derived in one direction: threat behaviour, then failure mode, then control, then test, then evidence. The threat behaviour came from the ARTEX reporting and the OWASP taxonomy. The failure modes became the 18 patterns. The controls came from the standards, not from invention; where a standard did not cover an observed weakness, the control was extended and the change recorded.

One such extension is API-03.1. The register originally covered OAuth 2.1 and FAPI 2.0 but had no requirement for SAML assertion validation, even though unsigned SAML assertions are on the FBI's list of exploited weaknesses [R6]. The control statement was extended to cover signature validation, audience and recipient checks, and replay protection, with the OWASP SAML Security Cheat Sheet as the anchor [R27]. The change is recorded in the changelog.

### Standards conflict resolution

Standards overlap and occasionally disagree. The resolutions used here are:

- **OAuth 2.1 is still an IETF draft.** The final FAPI 2.0 Security Profile is used as the normative profile for high-risk delegated access, with RFC 9700 as the current OAuth security baseline [R21][R26].
- **PCI DSS applies only where cardholder data is in scope.** It is used as a conditional overlay, not as a general API standard.
- **NIST SP 800-228 is the technical structure; SP 800-53r5 is the control catalogue; SP 800-207 supplies the zero trust rationale** [R10][R11][R12]. They are layered, not treated as alternatives.
- **CIS Controls v8.1 supersedes v8.** Only v8.1 numbering is used [R17].
- **Where standards differ on a threshold, the stricter value is adopted.** Token lifetime is the clearest case: 15 minutes for high-risk scopes, even where a standard permits longer.

### Limitations

The framework has no access to the institution's estate. The current-state column in the register is blank by design; the assessment is the institution's to make. Incident details are drawn from public reporting, and attributions are the reporters', not this document's. Control statements are design requirements, not a compliance attestation, and a green control matrix is not evidence that the control operates.

The threat picture is moving. ARTEX was removed from its repository in October 2026, but forks and derivatives remain, and the techniques are not novel [R8]. The framework should be reviewed quarterly and after any material change to HKMA guidance or the external attack surface.

### Maintenance

The register and the pattern catalogue are the editable sources. The narrative, the pattern cards and the full document are generated from them, so a change to a control statement propagates to every view. The review cycle is quarterly. Each review records what changed, why, and which sources were added or retired.
