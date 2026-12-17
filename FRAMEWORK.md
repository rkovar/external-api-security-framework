# External API Security: Control Framework and HKMA Response

**Version 1.3  |  17 December 2026  |  Cyber Security Architecture**

| Field | Value |
|---|---|
| Owner | Cyber Security Architecture |
| Audience | CISO, Chief Risk Officer, Head of Technology Risk, HKMA supervisory liaison |
| Classification | Internal |
| Companion artefacts | `register/` (control matrix and CSV, 82 controls with assessment columns); `diagrams/` (Figure 1 source and render) |
| Review cycle | Quarterly, and on any material change to HKMA guidance or the external attack surface |

*Generated 17 December 2026 from the control register, pattern catalogue and reference register. Edits made to this file will be overwritten on rebuild; edit the sources and regenerate.*

---

## Contents

1. The regulator is asking a question that a standards mapping does not answer
2. Scope: seven external API populations, not one estate
3. What ARTEX actually demonstrates
4. Three AI roles, three different control problems
5. Seven design principles and the trade-off each creates
6. Methodology
7. The control framework
8. The pattern catalogue
9. How the controls interrupt an ARTEX-style intrusion
10. Standards are the evidence layer, not the architecture
11. Where the 2018 HKMA Open API Framework is no longer sufficient
12. Responding to the HKMA: what to submit and what to hold
13. Metrics that would tell you whether this works
14. Implementation sequence
15. Decisions required
16. What would falsify this framework
17. Appendix A: Control register
18. References

Sections 1 to 5 make the argument and define the scope. Section 6 states the method, section 7 the control set and section 8 the pattern catalogue that translates it into operational failures. Sections 9 to 12 map the work to the threat, the standards and the supervisor. Sections 13 to 16 are the operating plan: metrics, sequencing, decisions and the test that would prove this framework wrong.

## The regulator is asking a question that a standards mapping does not answer

The HKMA circular of 2 June 2026 does not introduce a new control standard. It asks authorised institutions to "critically review and assess the sufficiency of their existing cyber defense controls" on the assumption that "the scale and speed of attacks will accelerate" ([HKMA, 2 June 2026](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260529-8-EN/20260529-8-EN.pdf)). It points back to the existing baseline: SPM module TM-C-1 and the Cyber Resilience Assessment Framework (C-RAF) 2.0.

The PCICSO Code of Practice issued the same week is a new statutory instrument, but it binds only institutions designated as critical infrastructure operators. For everyone else, the circular's ask is a review, not a new standard. The distinction matters for how the response is framed: an institution that is not designated should not present a PCICSO compliance programme where the supervisor asked for a calibration argument.

That phrasing matters. A response that lists OWASP, NIST and CIS controls demonstrates awareness. It does not demonstrate that those controls are calibrated for an adversary that can probe more than 500 paths in a burst, test a stolen credential across several systems, and move from a first compromised account to deep access in under three hours ([Google Threat Intelligence, 30 October 2026](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks)). The supervisor is asking about calibration and evidence, not coverage.

This framework is built around that distinction. It uses the standards as the evidence layer and organises the work around the attack class that the HKMA is worried about.

### Five decisions the framework asks for

1. **Treat the periphery as the security boundary.** Inventory every internet-reachable API, including broker portals, employee mobile backends and non-production environments, before buying another scanner. The weakest externally reachable service sets the institution's effective security level.
2. **Make a stolen credential worth less.** Move high-risk access to short-lived, sender-constrained tokens; use mutual TLS for machine-to-machine access; remove static secrets; stop treating an IP allow-list as authentication.
3. **Put authorization in the service and the business flow, not only at the gateway.** Object-level and function-level checks belong where the data lives. Business-flow limits, new-beneficiary cooling periods and maker-checker controls belong to the product owner, not to infrastructure.
4. **Detect behaviour and contain automatically.** The target is five minutes from a high-confidence signal to token revocation or client block, not five days to a post-mortem.
5. **Evidence the judgement, not the framework.** Map controls to C-RAF 2.0, the PCICSO Code of Practice and the October 2026 AI guidance, and report leading indicators that show whether the controls are operating.

### Three propositions behind the control design

**The periphery is the security boundary.** The South Korean intrusions entered through a broker-facing loan inquiry service and an employee mobile work-support system. Core banking was not the entry point ([CSA Labs, 6 November 2026](https://labs.cloudsecurityalliance.org/research/csa-research-note-agentic-intrusion-financial-api-abuse-2026/)). Most banks calibrate authentication, rate limiting and monitoring to the flagship mobile banking API. An adversary that searches the whole estate does not need to beat that API; it needs to find the one that was built by a business unit, inherited through an acquisition or left reachable in UAT.

**Valid credentials are the primary attack path.** ARTEX is often given compromised credentials and told to continue. It exploited unsigned SAML assertions, hardcoded administrator passwords in single-page application bundles and weak administrative credentials ([FBI FLASH-20261113-001](https://www.ic3.gov/CSA/2026/261113.pdf)). Perimeter defence assumes the attacker is outside. A large part of this activity is inside the trust boundary from the first request, which is why identity lifetime, scope and revocation matter more than another edge rule.

**The detection window is shorter than the change window.** ARTEX execution sequences ran in bursts of 2 to 25 seconds; one sequence produced 27 events in 23 seconds. In one intrusion, the actor went from a first compromised account to deep system access in about 15 minutes. A control that depends on a human reviewing an alert, opening a ticket and scheduling a change is not a control against this adversary. Containment has to be automated and measured in minutes.

### What would change this conclusion

The argument fails if the institution's external estate is already fully inventoried, reachable only through a deny-by-default gateway, and covered by object-level authorization tests. In that case the inventory and gateway controls are hygiene, not the main event, and the programme should concentrate on identity lifetime, business logic and response automation.

It also weakens if the institution's C-RAF 2.0 maturity is already Advanced in domains 2, 3 and 4. The gap would then be evidence automation and supervisory narrative rather than control design. The Control Matrix in the accompanying workbook includes a current-state column so that this can be tested against the actual estate rather than assumed.

What would not change the conclusion is a good penetration test result on the flagship channel. The Korean cases did not fail because the flagship channel was weak. They failed because nobody was looking at the periphery.

### What this framework is not

It is not a replacement for the C-RAF assessment or the PCICSO security management plan. It is a control layer that feeds both. It does not cover internal east-west APIs, which need a separate microsegmentation standard, or physical and ATM channels. It does not claim that any control set stops a determined attacker with valid credentials. It aims to limit what that attacker can do, how long they can do it and what the institution can prove afterwards.

---

## Scope: seven external API populations, not one estate

"External API" is not a single control population. A partner API that moves payment instructions and an employee mobile backend that displays shift rosters have different consumers, different data, different trust models and different failure modes. Applying one control profile to both produces a standard calibrated to the highest-volume channel and leaves the periphery under-protected.

| Population | Typical consumer | Trust model | Data class | Why it matters |
|---|---|---|---|---|
| Open banking and partner APIs | Third-party service providers, aggregators | OAuth delegated access, FAPI profile | Account, transaction, personal data | Highest regulatory visibility; Phase III and IV functions |
| Customer mobile and web backends | Retail and SME customers | User authentication plus device and app attestation | Account, transaction, personal data | Highest volume; primary target for bots and fraud |
| Broker and intermediary portals | Brokers, agents, dealers | Federated or local accounts, often weak MFA | Loan applications, customer data | Entry point in the South Korean campaign |
| Employee mobile backends | Staff and contractors | Corporate SSO, device management | Customer and operational data | Entry point in the South Korean campaign |
| Machine-to-machine payment and settlement APIs | Partner banks, payment schemes | Mutual TLS, IP allow-list, file transfer | Payment instructions | Direct fund movement; highest financial impact |
| Third-party SaaS integrations and webhooks | Vendors and platform providers | OAuth application grants, API keys, HMAC | Tenant-wide data | Supply chain amplification; 2,250 downstream tenants in the ConnectWise campaign |
| Agent and tool APIs | Internal agents, MCP clients, automation | Workload identity, token exchange | Depends on the tool | Newest population and the least governed |

Non-production environments are not a population. They are an exposure overlay that applies to all seven. An internet-reachable UAT environment with production data or shared credentials is a production incident waiting for a date.

The framework deliberately excludes internal east-west APIs. They face a different threat model, mostly compromised workloads rather than external automation, and mixing them into this scope dilutes the external controls. A separate service-to-service standard should cover workload identity, service mesh policy and internal authorization.

---

## What ARTEX actually demonstrates

ARTEX is an open-source, multi-agent penetration testing framework written in Go, released on GitHub in July 2026 and removed by its developer on 8 October 2026 after widespread malicious use. It abstracts the attack lifecycle across six specialised sub-agents and uses external models, most often Chinese-origin models accessed through resellers ([FBI FLASH](https://www.ic3.gov/CSA/2026/261113.pdf); [Google Threat Intelligence](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks)). Removal did not stop it. Community forks, localised variants and a commercial version continue to circulate, and researchers counted more than 1,600 publicly exposed ARTEX consoles by early November 2026.

The campaign facts that matter for control design are these:

- South Korean financial institutions were breached between late September and early October 2026. Personal information from approximately 67,000 individuals was exfiltrated.
- A multi-tenant backup vendor was compromised, and the actor attempted sign-ins to more than 2,250 downstream tenants.
- Some intrusions reached privileged cloud access in under three hours; one reached deep system access in about 15 minutes.
- The tool is forensically noisy. It generates high volumes of failed attempts, iterative variants and duplicate requests, but it moves faster than a coordinated human response.

### The exploit list is ordinary

The FBI's TTP table reads like a list of problems the industry has known about for a decade: missing authentication on Web APIs, insecure direct object references, SQL injection, server-side template injection, XML external entities, server-side request forgery, unsigned SAML assertions, anonymous file upload, hardcoded administrator passwords in JavaScript bundles and weak administrative credentials ([FBI FLASH](https://www.ic3.gov/CSA/2026/261113.pdf)).

None of that is novel. The novelty is the cost of finding it. A human tester with a two-week engagement samples. An agentic framework can enumerate the estate, try each path, read the error, adjust and continue, at a marginal cost close to the price of model tokens. The practical consequence is that an endpoint nobody has looked at is no longer a low-probability target. It is an unclaimed one.

### Four properties that change control design

| Property | What was observed | What it means for controls |
|---|---|---|
| Speed | Bursts of 2 to 25 seconds; 27 events in 23 seconds; 500+ web requests in a reconnaissance sweep | Static, human-paced controls fail. Rate limits must bind per identity and per session; containment must be automated. |
| Valid identities | Compromised credentials supplied to the framework; abuse of service principals and OAuth applications | Blast radius matters more than perimeter. Short token lifetimes, scoped scopes and object-level authorization limit what a valid identity can do. |
| Business-logic awareness | Micro-value test transfers before larger transfers; settlement and disbursement APIs abused; modified client packages | Schema validation is not enough. Velocity, amount bands, new-beneficiary cooling periods and maker-checker controls are the interrupting controls. |
| Noise | High volumes of failed attempts, incremental file names, multiple sub-agents overwriting one another | Detection must correlate and prioritise. Alerting on every 404 is not detection; it is a denial-of-service against the SOC. |

### What ARTEX does not tell you

ARTEX does not prove that a particular institution is exposed. It proves that the attack class is viable and that the search cost has fallen. The correct inference is not "buy an ARTEX detector". It is "find out how many externally reachable APIs you have that are not covered by the controls in this framework". That is an inventory question before it is a technology question.

It also does not follow that every bank needs to match the attackers' tooling. Agentic red-team tools are useful for testing, but only under written scope and time limits. ARTEX itself does not verify that an engagement is authorised; its default blocklist covers only certain government and academic domains ([CSA Labs](https://labs.cloudsecurityalliance.org/research/csa-research-note-agentic-intrusion-financial-api-abuse-2026/)).

---

## Three AI roles, three different control problems

Most API security programmes conflate three things when they add "AI" to the scope. They are separate threats with separate owners and separate evidence.

| Role | What it is | Primary threat | Control family | HKMA anchor | Accountable owner |
|---|---|---|---|---|---|
| AI as attacker | ARTEX-class frameworks and AI-assisted human operators | Automated reconnaissance, credential abuse, business-logic exploitation | API-01, API-04, API-07, API-09, API-12 | Circular on AI-empowered threats, 2 June 2026 | CISO |
| AI as client | Agents, MCP clients, automation calling the bank's APIs | Excessive agency, shared credentials, runaway actions, unattributable activity | API-03, API-11 | AI supervisory guidance, 15 October 2026 | CIO or AI owner |
| AI as component | A model inside an API or workflow | Prompt injection, unsafe output handling, data leakage, model supply chain | API-11 | AI supervisory guidance, 15 October 2026 | AI owner with Application Security |

The distinction has a practical consequence. The June 2026 circular is about the first role: an adversary using AI to attack the bank. The October 2026 AI guidance is mainly about the second and third: the bank using AI, and the controls it needs over that use. A response that answers both with a single "AI security" workstream will miss one of them.

The October 2026 guidance is specific about the third role. It expects layered cybersecurity and access controls against attempts to manipulate AI-generated outcomes through data poisoning or prompt injection, and it states that institutions "should not rely solely on model instructions or filters" ([HKMA, 15 October 2026](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20261015-2-EN/20261015-2-EN.pdf)). That is a design instruction: put deterministic controls around the model, not inside it.

---

## Seven design principles and the trade-off each creates

**1. The periphery is the boundary.** Control standard should be set by the least-protected externally reachable API, not by the most important one. The trade-off is cost: inventorying and gatewaying peripheral services is less glamorous than protecting the flagship channel, and the business units that own them will resist the latency and change control.

**2. Authenticate the software and the human separately.** Every API call has at least two identities: the calling workload and the end user. NIST SP 800-228 makes this explicit ([NIST SP 800-228](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-228.pdf)). The trade-off is more identity plumbing and more complex logs, but without it an incident review cannot answer whether the user or the service acted.

**3. Authorize the object, not the endpoint.** An endpoint that returns "account details" is not authorized because the caller is authenticated. It is authorized because this caller may see this account. The trade-off is that the gateway cannot make that decision alone; the service that owns the data must participate.

**4. Treat the client as hostile.** Mobile binaries can be modified, JavaScript bundles are public and API keys in either are identifiers, not secrets. The trade-off is that attestation and request signing exclude some genuine users and require fallback paths for accessibility, old devices and partner integrations.

**5. Bind every token to a key and a short life.** A bearer token is a password that works until it expires. Sender-constrained tokens using mutual TLS or DPoP change the attacker's task from stealing a string to compromising a key ([FAPI 2.0](https://openid.net/specs/fapi-security-profile-2_0-final.html)). The trade-off is more frequent refresh, more identity-provider configuration and partner-side changes.

**6. Detect behaviour, not signatures.** Tool names, IP addresses and file hashes change within hours. Burst velocity, sequential enumeration, mass record access and server-originated calls to LLM API endpoints are more durable signals. The trade-off is tuning effort and false positives, especially where bulk access is legitimate for some roles.

**7. Design for containment, not just prevention.** Assume a valid credential will be stolen. The design question is how far it gets, how fast the institution notices and how quickly it can be revoked. The trade-off is investment in segmentation, identity governance and response automation that produces no visible feature and therefore competes poorly for budget.

## Methodology

This section describes how the framework was built, what it rests on, and what it does not claim. It exists because a control matrix without a stated method is a list of opinions with citations attached.

### Source selection

Three classes of source were used. Primary regulatory text was read directly: the HKMA circulars of 2 June and 15 October 2026, the PCICSO Code of Practice and the 2018 Open API Framework [R1][R2][R3][R4]. Standards were read at the document level, not through summaries: NIST SP 800-228 and SP 800-53r5, the OWASP API Security Top 10 and ASVS 5.0, CIS Controls v8.1 and the CIS API Security Guide, PCI DSS 4.0.1, ISO/IEC 27001:2022 and the FAPI 2.0 Security Profile [R10][R11][R13][R14][R17][R18][R19][R20][R21].

Incident evidence came from first-party reporting: the FBI FLASH on ARTEX, CrowdStrike's and Google Threat Intelligence's analyses of the South Korean intrusions, and the CSA Labs research note [R6][R7][R8][R9]. Secondary legal analysis was used only to interpret the regulatory posture, and is labelled as such [R29].

Sources were excluded if they were unattributed, undated, marketing material, or repeated a claim without a traceable origin. The evidence cut-off is 14 December 2026. Anything published after that date is out of scope for this version.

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

## The control framework

The framework has 12 domains and 82 controls. Each control has an owner, a test procedure, an evidence artefact and a KRI in the accompanying workbook. The report carries the control statement and the primary standard anchor; the workbook carries the full mapping to OWASP ASVS 5.0, NIST SP 800-53r5, CIS v8.1, the CIS API Security Guide, PCI DSS 4.0.1, ISO/IEC 27001:2022 and the HKMA anchors.

The maturity levels are not a scorecard. They are an implementation order.

- **Baseline (50 controls).** Required for every external API. An institution that has not implemented these should not be investing in Advanced controls.
- **Intermediate (25 controls).** Expected for high-inherent-risk APIs and for institutions at C-RAF Intermediate maturity.
- **Advanced (7 controls).** Leading practice for the highest-risk APIs and for institutions targeting C-RAF Advanced maturity.

The order matters more than the count. A bank that implements all 82 controls at a superficial level is worse off than one that implements the 50 Baseline controls with evidence.

An 82-control matrix is itself a coverage artefact, which is the thing the opening section argued against. The defence is not that the matrix is short. It is that each row is assessed on whether the control is operating against the actual estate, not on whether a standard can be cited for it, and that the Baseline tier is the only part a supervisor should expect to see evidenced in the first year. If the matrix becomes a checklist completed by the team that built the APIs, it has failed regardless of how many rows are green.

![Control placement across the external API request path](diagrams/control_architecture.png)

*Figure 1: Control placement. Identity, gateway, service and data controls are enforced at different points; the SIEM and CI/CD planes observe and constrain all of them.*

### API-01  Inventory, exposure and lifecycle

**Objective.** Know every external API, who owns it, what data it touches, and whether it should be reachable at all.

**Why it matters.** ARTEX-class tooling finds what the institution has not catalogued. The Korean intrusions entered through a broker loan-inquiry service and an employee mobile backend, not the core banking platform. Inventory is the control that decides whether the rest of the framework applies.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-01.1 | Maintain one authoritative register of every externally reachable API, covering customer, partner, broker, employee, mobile-backend, machine-to-machine and agent/tool populations, with owner, data classification, authentication model, business criticality and lifecycle state. Unknown endpoints found in production are logged as security incidents, not backlog items. | Detect | Baseline | API9:2023 | REC-API-4.2, REC-API-4.3 |
| API-01.2 | Maintain an internet-exposure register that maps every public hostname, IP address and port to an API, its gateway route and its owning team, and reconcile it monthly against independent external attack-surface scans. | Detect | Baseline | API9:2023 | REC-API-4.3 |
| API-01.3 | Internet-exposed non-production environments are prohibited by default. Where a documented exception exists, it carries production-equivalent authentication, data masking, rate limits and monitoring, and no production secrets or data. | Prevent | Baseline | API9:2023 | REC-API-4.4 |
| API-01.4 | Every external API has a versioned, machine-readable specification (OpenAPI 3.1, AsyncAPI or protobuf IDL) that declares its security schemes, scopes, data fields and error model. The specification is a release artefact and is diffed in the pipeline. | Prevent | Baseline | API9:2023 | REC-API-1, REC-API-2, REC-API-3 |
| API-01.5 | Deprecated and zombie APIs have a named owner, a published sunset date, a consumer migration plan and an enforced shutoff. No endpoint remains reachable after its sunset date without a time-bound risk acceptance. | Prevent | Intermediate | API9:2023 | REC-API-4.4 |
| API-01.6 | Automated API discovery runs at least weekly and reconciles observed traffic against the declared inventory. Differences above an agreed threshold are escalated to the API governance forum. | Detect | Intermediate | API9:2023 | REC-API-4.3, REC-API-8 |
| API-01.7 | Each external API has a named product owner and a security champion accountable for control evidence. Ownership is recorded in the inventory and tested annually. | Prevent | Baseline | API9:2023 | REC-API-4.2 |

**What good looks like.** A workable register is built from observed traffic, not from the CMDB. Every entry has an owner, a data classification and a gateway route, and the exposure register is reconciled to an independent external scan every month. Unknown endpoints create a ticket with a 24-hour triage SLA. The common failure is a register that lists APIs but not the hostnames that expose them; the two views must reconcile or the inventory is a fiction.

*Full mapping and evidence: see the Control Matrix, rows API-01.*

### API-02  Secure design and secure development lifecycle

**Objective.** Remove classes of weakness before code reaches production, and make security evidence a release artefact.

**Why it matters.** The ARTEX exploit list is ordinary: missing authentication, IDOR, SQL injection, SSTI, XXE, SSRF, hardcoded administrator passwords in JavaScript bundles. These are design and coding failures, not novel attacks. Machine-speed exploitation raises the cost of shipping them.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-02.1 | Each external API has a threat model covering STRIDE, API-specific abuse cases and agentic misuse cases (automation, enumeration, business-logic abuse). It is reviewed at design, before material change and annually. | Prevent | Baseline | API1 to API10 | REC-API-4 |
| API-02.2 | A security design review gate precedes build for new external APIs and for changes to authentication, authorization, scopes, data fields or business flows. Release is blocked without sign-off. | Prevent | Baseline | API2, API5, API6 | REC-API-4, REC-API-6 |
| API-02.3 | Secure coding standards align to OWASP ASVS 5.0 Level 2, and Level 3 for high-risk APIs, and explicitly cover injection, deserialization, SSRF, mass assignment, race conditions and error handling. | Prevent | Baseline | API1, API3, API7, API8 | REC-API-5 |
| API-02.4 | CI pipelines run SAST, SCA, secret scanning, infrastructure-as-code scanning and API specification linting on every merge. Critical findings block release and are tracked to closure. | Prevent | Baseline | API8, API9 | REC-API-4 |
| API-02.5 | DAST and API-aware fuzzing run on every release candidate and continuously against production in non-destructive mode. Authenticated scans cover at least two privilege levels. | Detect | Intermediate | API1 to API10 | REC-API-5 |
| API-02.6 | Every release produces a signed SBOM and provenance attestation. Dependencies are pinned, verified and monitored for new vulnerabilities throughout their support life. | Prevent | Intermediate | API8, API10 | REC-API-4 |
| API-02.7 | Change management requires security approval for new endpoints, scopes, data fields, rate-limit changes and authentication changes. Emergency changes are reviewed within 24 hours. | Prevent | Baseline | API8, API9 | REC-API-4 |

**What good looks like.** The design review has to happen before the architecture is fixed. A gate that runs after the data model, the scope list and the client contract are agreed produces findings that become risk acceptances. Threat models should include an abuse-case section that asks how the API could be used as designed to move money, enumerate customers or bypass a control.

*Full mapping and evidence: see the Control Matrix, rows API-02.*

### API-03  Identity, authentication and non-human identity

**Objective.** Bind every request to a verifiable human or workload identity, with credentials that are short-lived, narrowly scoped and hard to replay.

**Why it matters.** ARTEX often operates with valid credentials. It exploited unsigned SAML assertions, weak administrator credentials and credential material found in files. The defensive question is not only how to keep attackers out, but how little a stolen credential is worth once they are in.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-03.1 | Delegated customer and partner access uses OAuth 2.1 and the FAPI 2.0 Security Profile: authorization code with PKCE, pushed authorization requests, exact redirect URI matching, no implicit flow and no password grant. SAML assertions and OIDC ID tokens are signature-validated, audience- and recipient-checked, time-bound and replay-protected; unsigned assertions are rejected. | Prevent | Baseline | API2:2023 | REC-API-11-4 |
| API-03.2 | High-risk access tokens are sender-constrained using mutual TLS (RFC 8705) or DPoP (RFC 9449). Bearer tokens are accepted only for low-risk, read-only scopes with a documented exception. | Prevent | Intermediate | API2:2023 | REC-API-11-3 |
| API-03.3 | Access tokens live no longer than 15 minutes for high-risk scopes and 60 minutes for low-risk scopes. Refresh tokens rotate on use, and revocation propagates to all resource servers within 5 minutes. | Prevent | Baseline | API2:2023 | REC-API-11-3 |
| API-03.4 | Machine-to-machine partner APIs use mutual TLS with certificate pinning or a private trust anchor. IP allow-listing is a supplementary signal, never the primary authentication control. | Prevent | Baseline | API2:2023 | REC-API-11-2 |
| API-03.5 | API keys are used only as client identifiers, are hashed at rest, scoped to a single API and environment, rotated at least every 90 days, and never authorize a fund movement or data export on their own. | Prevent | Baseline | API2:2023 | REC-API-11 |
| API-03.6 | Every non-human identity (workload, service account, integration, agent) is inventoried with owner, purpose, credential type, scopes, last-used date and expiry. Orphaned identities are disabled within 30 days. | Prevent | Baseline | API2:2023 | REC-API-11-2 |
| API-03.7 | Static long-lived secrets are prohibited in code, configuration and CI variables. Workloads use workload identity federation or a secrets manager issuing credentials of 24 hours or less. | Prevent | Intermediate | API2:2023 | REC-API-11-3 |
| API-03.8 | Customer-facing APIs that return account, transaction or personal data require multi-factor authentication, with phishing-resistant methods for high-risk operations and step-up authentication for sensitive actions. | Prevent | Baseline | API2:2023 | REC-API-11-1 |

**What good looks like.** The identity provider is usually configured correctly. The failures sit in the resource servers, which cache tokens longer than the policy says, accept bearer tokens for compatibility, or trust a scope that was granted for a different purpose. Test revocation end to end, and inventory non-human identities as a separate population with their own review cycle.

*Full mapping and evidence: see the Control Matrix, rows API-03.*

### API-04  Authorization and business logic

**Objective.** Decide, on the server, whether this subject may perform this function on this object right now, and constrain what a legitimate function can be used for.

**Why it matters.** Three of the OWASP API Top 10 risks are authorization failures. ARTEX exploited IDOR and business flows directly. Agentic tooling makes business-logic abuse cheaper: a one-rupee test transfer and a settlement instruction look identical to a schema validator.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-04.1 | Every request that references an object performs server-side object-level authorization against the authenticated subject and the object's current owner. Client-supplied identifiers are never trusted as proof of entitlement. | Prevent | Baseline | API1:2023 | REC-API-6.1 |
| API-04.2 | Function-level authorization is deny-by-default and enforced centrally. Administrative and operational functions are exposed on a separate control plane with separate credentials and network path. | Prevent | Baseline | API5:2023 | REC-API-6.1 |
| API-04.3 | Responses are filtered by field-level authorization. Request bodies use allow-lists of writable fields, and privileged fields such as role, limit, status and balance cannot be set by external callers. | Prevent | Baseline | API3:2023 | REC-API-6, REC-API-7 |
| API-04.4 | Authorization decisions are made by a central policy decision point using policy-as-code, with the decision, policy version and input attributes logged for every request. | Prevent | Intermediate | API1, API5 | REC-API-6.1 |
| API-04.5 | Sensitive business flows (payments, disbursements, settlements, beneficiary changes, limit changes) enforce velocity limits, amount bands, new-beneficiary cooling periods and maker-checker approval where the risk warrants it. | Prevent | Baseline | API6:2023 | Runtime protections section 3.2 |
| API-04.6 | High-value transactions bind the request to the user's intent using a signed request or nonce plus timestamp, and mobile APIs verify app integrity through platform attestation. | Prevent | Intermediate | API6:2023 | REC-API-11-3 |
| API-04.7 | Segregation of duties is enforced for high-impact API operations. Break-glass access is time-bound, dual-approved, fully logged and reviewed within one business day. | Prevent | Baseline | API5:2023 | Runtime protections section 3.2 |
| API-04.8 | Entitlements for external consumers and non-human identities are recertified quarterly. Unused scopes and permissions are removed, and recertification evidence is retained. | Prevent | Intermediate | API5:2023 | REC-API-6.1 |

**What good looks like.** Object-level authorization belongs in the service that owns the data, because only that service knows who owns the record. The gateway can enforce coarse policy, but it cannot decide whether account 123 belongs to this caller. Automated negative tests matter more than code review: create two identities and attempt cross-object access on every endpoint that takes an identifier.

*Full mapping and evidence: see the Control Matrix, rows API-04.*

### API-05  Input, output and injection resistance

**Objective.** Treat every field, file, header and nested object as hostile, and make injection and parser abuse structurally difficult.

**Why it matters.** ARTEX used SQL injection, SSTI, XXE and SSRF as routine entry paths. It also fuzzed more than 500 web paths to find endpoints the institution had forgotten. Strict schemas reduce both the attack surface and the noise that hides a real attack.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-05.1 | Every request and response is validated against a strict schema at the gateway and again in the service. Unknown fields are rejected, and types, lengths, ranges and formats are enforced. | Prevent | Baseline | API3, API8 | REC-API-3, REC-API-5 |
| API-05.2 | All database access uses parameterized queries or ORMs. No dynamic SQL, operating-system command or template construction from untrusted input is permitted, and output is encoded for its context. | Prevent | Baseline | API8:2023 | REC-API-5 |
| API-05.3 | Outbound requests from APIs use an allow-list of destinations and schemes. Cloud metadata endpoints, link-local addresses and internal ranges are blocked, with DNS rebinding protections. | Prevent | Baseline | API7:2023 | REC-API-5 |
| API-05.4 | Deserialization of untrusted data is prohibited or restricted to safe formats with type allow-lists. XML parsers disable external entities and DTDs. | Prevent | Baseline | API8:2023 | REC-API-5 |
| API-05.5 | File uploads are validated for type, size and content, scanned for malware, stored outside the web root with randomized names, and never executed or served with active content types. | Prevent | Baseline | API8:2023 | REC-API-5 |
| API-05.6 | GraphQL endpoints enforce depth and complexity limits, disable introspection in production, use persisted queries and apply field-level authorization. WebSocket endpoints authenticate at handshake and re-validate authorization per message. | Prevent | Intermediate | API4, API5 | REC-API-10 |

**What good looks like.** Rejecting unknown fields is the highest-value schema decision, because it closes mass assignment and stops parameter probing at the same time. Validate at the gateway and again in the service; a direct internal call that bypasses the gateway must still be validated. Egress allow-lists are the practical SSRF control, and they need an owner and a review cycle.

*Full mapping and evidence: see the Control Matrix, rows API-05.*

### API-06  Data protection and privacy

**Objective.** Limit what an API returns, protect it in transit and at rest, and keep sensitive data out of logs and error paths.

**Why it matters.** The South Korean campaign exfiltrated personal data from approximately 67,000 individuals. Bulk data theft is the objective, and excessive data exposure is the shortcut. Field-level control is cheaper than breach notification.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-06.1 | All external API traffic uses TLS 1.2 or above with TLS 1.3 preferred, strong cipher suites, HSTS and automated certificate lifecycle management. Weak protocols and ciphers are disabled. | Prevent | Baseline | API8:2023 | REC-API-9 |
| API-06.2 | Responses return only the fields required for the stated purpose. Each field is annotated in the specification as public or internal, with its sensitivity class, and the gateway enforces the annotation. | Prevent | Baseline | API3:2023 | REC-API-6, REC-API-7 |
| API-06.3 | Sensitive data at rest is encrypted with keys managed in a KMS or HSM. Card data is tokenized, keys rotate on a defined schedule, and separation of duties applies to key custody. | Prevent | Baseline | API3:2023 | REC-API-9 |
| API-06.4 | Logs, traces and error responses never contain full card numbers, credentials, tokens, session identifiers or unmasked personal data. Correlation IDs replace sensitive identifiers. | Prevent | Baseline | API3:2023 | REC-API-8 |
| API-06.5 | Cross-border data flows and offshore processing are mapped, approved and consistent with the PDPO and outsourcing requirements. Data residency is enforced technically where required. | Prevent | Intermediate | API3:2023 | REC-API-7 |
| API-06.6 | CORS origins are allow-listed, cache-control is set for sensitive responses, content-type sniffing is disabled, and security headers are applied consistently at the edge. | Prevent | Baseline | API8:2023 | REC-API-10 |

**What good looks like.** Return less. Every field that exists because a developer found it convenient is a field that can be exfiltrated. Annotate fields as public or internal in the specification and enforce the annotation at the gateway. Treat logs, traces and error responses as a data store with the same classification as the database, because they are often the largest uncontrolled copy of customer data.

*Full mapping and evidence: see the Control Matrix, rows API-06.*

### API-07  Resource consumption and abuse resistance

**Objective.** Make automated volume expensive for the attacker and cheap for the institution to detect.

**Why it matters.** Agentic frameworks operate in compressed bursts: one observed ARTEX sequence ran 27 events in 23 seconds; another made more than 500 web requests. Per-IP limits do not bind a distributed agent. Behavioural limits do.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-07.1 | Rate limits are applied per identity, per endpoint and per operation cost, not only per IP address. Limits are documented in the API specification and enforced at the gateway and the service. | Prevent | Baseline | API4:2023 | REC-API-10, Appendix C |
| API-07.2 | Quotas, concurrency limits, request-size limits, response-size limits and processing-time limits are configured for every external API, consistent with NIST SP 800-228 Appendix C. | Prevent | Baseline | API4:2023 | REC-API-10, Appendix C |
| API-07.3 | Mobile and browser APIs use bot management and app attestation. Automated traffic that fails attestation is challenged, throttled or blocked according to risk. | Prevent | Intermediate | API6:2023 | REC-API-10 |
| API-07.4 | Enumeration is resisted through uniform error responses, bounded pagination, per-session record-access caps and unpredictable identifiers. Sequential identifier probing triggers an alert. | Detect | Baseline | API1, API4 | REC-API-6.1, REC-API-10 |
| API-07.5 | Edge DDoS protection, autoscaling and circuit breakers are configured with cost guardrails so that volumetric abuse cannot exhaust capacity or budget. | Prevent | Baseline | API4:2023 | REC-API-10 |
| API-07.6 | Adaptive throttling responds to behavioural signals (velocity, error rate, sequential access, off-hours activity, ASN reputation) within one minute of detection. | Respond | Advanced | API4, API6 | Runtime protections section 3.2 |
| API-07.7 | Deception assets (canary tokens, decoy endpoints, honeypot credentials) are deployed in the external API estate and monitored. Any interaction is treated as a high-severity signal. | Detect | Advanced | API9:2023 | Runtime protections section 3.2 |

**What good looks like.** Per-IP limits fail against distributed agents. Per-identity limits fail when the attacker creates identities. Use both, and add a per-session record cap so that enumeration succeeds slowly rather than not at all. Behavioural throttling is the only limit calibrated for machine speed; it should trigger on velocity, error rate, sequential access and off-hours activity.

*Full mapping and evidence: see the Control Matrix, rows API-07.*

### API-08  Platform and configuration hardening

**Objective.** Remove the misconfigurations that turn a reachable endpoint into an administrative foothold.

**Why it matters.** ARTEX abused Kudu administrative APIs to run commands and staged web shells through application servers. Exposed management planes are part of the external API attack surface even when they are not called APIs.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-08.1 | The API gateway is the single policy enforcement point for external traffic. No API is reachable except through the gateway, and bypass paths are detected and blocked. | Prevent | Baseline | API8:2023 | REC-API-4.1, REC-API-4.3 |
| API-08.2 | API gateways, Kubernetes, operating systems, databases and cloud services are hardened to current CIS Benchmarks. Configuration drift is scanned continuously and remediated within defined SLAs. | Prevent | Baseline | API8:2023 | REC-API-4 |
| API-08.3 | Management planes (admin consoles, CI/CD, Kudu/SCM, hypervisors, backup platforms) are not internet-facing. Administrative access requires a trusted path, a privileged access workstation and phishing-resistant MFA. | Prevent | Baseline | API8:2023 | REC-API-4 |
| API-08.4 | Production deployments disable debug endpoints, verbose errors, directory listing, default accounts and sample applications. Error responses return a correlation ID only. | Prevent | Baseline | API8:2023 | REC-API-10 |
| API-08.5 | API-aware WAF and virtual patching run in blocking mode for known attack classes, with documented exceptions and expiry dates. Virtual patches do not substitute for code fixes. | Prevent | Baseline | API8:2023 | REC-API-10 |
| API-08.6 | Container images are minimal, signed and scanned. Admission control blocks unsigned or vulnerable images, and runtime protection detects unexpected processes and file writes. | Prevent | Intermediate | API8:2023 | REC-API-4 |

**What good looks like.** A gateway is only a control if nothing can route around it. Management planes, publishing endpoints and CI/CD interfaces are part of the external attack surface even when they are not called APIs. Enforce gateway-only access with network policy, not with a DNS convention, and treat publishing credentials as administrative credentials.

*Full mapping and evidence: see the Control Matrix, rows API-08.*

### API-09  Logging, detection and response

**Objective.** See machine-speed activity while it is happening, and contain it in minutes rather than days.

**Why it matters.** ARTEX is forensically noisy, but the detection window is short. Mandiant's assessment is that the speed advantage, not stealth, is what defeats defenders. Logging without automated response only produces a better post-mortem.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-09.1 | Every API request produces structured telemetry with timestamp, client ID, authenticated subject, endpoint, method, status, latency, bytes, authorization decision and trace ID. Logs are shipped off-host in near real time. | Detect | Baseline | API10 (inverse) | REC-API-8 |
| API-09.2 | API and identity logs are retained for at least 12 months, with 90 days immediately searchable. A tamper-evident copy is stored in a separate trust domain. | Detect | Baseline | API10 (inverse) | REC-API-8 |
| API-09.3 | Detection use cases cover agentic tactics: burst velocity, sequential enumeration, credential testing, mass record access, unusual user agents, off-hours activity and server-originated calls to LLM API endpoints. | Detect | Intermediate | API4, API6, API9 | Runtime protections section 3.2 |
| API-09.4 | Identity anomaly detection covers new credential additions, privilege grants, consent changes, token replay, impossible travel and authentication from hosting or proxy ASNs. | Detect | Intermediate | API2:2023 | REC-API-11 |
| API-09.5 | Automated response playbooks can disable an identity, revoke tokens, throttle a client, isolate a service and open an incident within 5 minutes of a high-confidence alert. | Respond | Intermediate | API2, API6 | Runtime protections section 3.2 |
| API-09.6 | Incident classification and notification procedures align with HKMA and PCICSO obligations, including decision logs, evidence preservation and regulator communication templates. | Respond | Baseline | API9:2023 | Runtime protections section 3.2 |
| API-09.7 | Tabletop and red-team exercises simulate an agentic adversary against external APIs at least annually. Findings feed the control roadmap and Cyber Resilience Testing Framework preparation. | Detect | Intermediate | API1 to API10 | Runtime protections section 3.2 |

**What good looks like.** The minimum telemetry set is specified in NIST SP 800-228: timestamp, client ID, request and response status, endpoint identifier. Add the authenticated subject and the authorization decision. Detection should be built from behaviour rather than tool names, and containment should be automated for low-blast-radius actions such as token revocation and client throttling.

*Full mapping and evidence: see the Control Matrix, rows API-09.*

### API-10  Third-party, partner and supply chain

**Objective.** Extend the same control standard to every organisation whose identity, code or data path touches the API estate.

**Why it matters.** ARTEX campaigns compromised a multi-tenant backup vendor and attempted sign-ins to more than 2,250 downstream tenants. A third party with tenant-wide API scopes is part of your external API surface, whether or not you call it one.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-10.1 | Third-party service providers with API access complete an API-specific security assessment before onboarding and annually thereafter, covering authentication, authorization, encryption, logging, incident response and sub-processors. | Prevent | Baseline | API10:2023 | REC-API-4.2 |
| API-10.2 | Partner onboarding defines scopes, data fields, rate limits, authentication method and incident contacts in a signed security schedule. Partners test against a sandbox before production. | Prevent | Baseline | API10:2023 | REC-API-4.2 |
| API-10.3 | Ongoing supplier monitoring includes attestation review, breach notification, concentration risk and exit planning. Material changes trigger reassessment. | Detect | Intermediate | API10:2023 | REC-API-4.2 |
| API-10.4 | Inbound webhooks are authenticated with HMAC signatures and timestamp or nonce replay protection. Outbound webhooks use TLS, retries with backoff and signed payloads. | Prevent | Baseline | API10:2023 | REC-API-11 |
| API-10.5 | SaaS integrations and OAuth consent grants are inventoried. New grants, high-privilege scopes and credential additions trigger alerts, and unused integrations are revoked. | Detect | Intermediate | API10:2023 | REC-API-11 |
| API-10.6 | Fourth-party and LLM-provider risk is assessed for data use, training, residency, model changes and continuity. Contracts prohibit training on bank data and require incident notification. | Prevent | Advanced | API10:2023 | REC-API-7 |

**What good looks like.** A SOC 2 report does not answer API-specific questions. Ask for the scope of the report, the API inventory, the sub-processors and the last penetration test. Search for OAuth applications by application ID rather than display name, because attackers rename applications, and preserve evidence before deleting an integration.

*Full mapping and evidence: see the Control Matrix, rows API-10.*

### API-11  AI and agent-specific controls

**Objective.** Govern AI as an attacker capability, as an API consumer and as a component inside the API, without conflating the three.

**Why it matters.** An agent calling an API is not a browser. It has its own identity, its own failure modes and its own speed. HKMA's October 2026 guidance expects an AI inventory, human oversight, kill switches and controls against prompt injection, and explicitly warns against relying on model instructions alone.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-11.1 | Every AI use case that exposes or consumes an external API is recorded in the AI inventory with owner, model, provider, risk class, data flows and approval status, consistent with the HKMA guidance of 15 October 2026. | Detect | Intermediate | API9:2023 | REC-API-4.2 |
| API-11.2 | External content, tool output and model output are treated as untrusted. Instructions and data are separated, outputs are validated against a schema, and model output cannot directly trigger privileged actions. | Prevent | Intermediate | API6, API10 | Runtime protections section 3.2 |
| API-11.3 | Each agent has its own identity and credentials. Agents never share human credentials. Delegation uses token exchange (RFC 8693) with narrow, time-bound scopes. | Prevent | Intermediate | API2:2023 | REC-API-11-2 |
| API-11.4 | Agent permissions use least privilege and rich authorization requests (RFC 9396). Per-action consent, spend limits and velocity limits apply to high-impact operations. | Prevent | Advanced | API5, API6 | REC-API-6.1 |
| API-11.5 | High-impact agent actions require human approval. Agents have maximum step, time and spend budgets, and a tested kill switch that revokes credentials and stops execution. | Prevent | Advanced | API6:2023 | Runtime protections section 3.2 |
| API-11.6 | Agent activity is logged end to end (prompt, tool call, decision, model version) and monitored for anomalous tool use, data access and attempts to bypass policy. | Detect | Intermediate | API9:2023 | REC-API-8 |
| API-11.7 | MCP and tool servers authenticate every caller, expose only an allow-listed set of tools, validate inputs, run with least privilege and are isolated from production data unless explicitly authorized. | Prevent | Advanced | API1, API5 | REC-API-11 |

**What good looks like.** The most common failure is an agent using a shared service account with broad scopes. That makes attribution impossible and revocation all-or-nothing. Give each agent its own identity, delegate through token exchange with narrow and time-bound scopes, and test the kill switch in production with a benign agent.

*Full mapping and evidence: see the Control Matrix, rows API-11.*

### API-12  Assurance, testing and regulatory evidence

**Objective.** Prove that the controls operate, not just that they are documented, and produce that proof in the form a supervisor can test.

**Why it matters.** The HKMA June 2026 circular does not prescribe new controls. It asks institutions to judge whether existing arrangements are fit for purpose and to evidence that judgement. A control catalogue without test results does not answer that question.

| ID | Control | Type | Maturity | OWASP API 2023 | NIST SP 800-228 |
|---|---|---|---|---|---|
| API-12.1 | Control evidence is collected automatically where possible and mapped to the control matrix. Manual evidence is versioned, dated and signed. | Detect | Intermediate | API1 to API10 | REC-API-4 |
| API-12.2 | Independent penetration testing covers external APIs annually and after material change, including peripheral systems, business-logic abuse and authenticated multi-role testing. | Detect | Baseline | API1 to API10 | REC-API-5 |
| API-12.3 | An adversarial exercise using agentic tooling is run at least annually under written rules of engagement, with scope, time limits and data-handling constraints. | Detect | Advanced | API1 to API10 | REC-API-5 |
| API-12.4 | Second-line control testing samples each domain at least annually. Results, exceptions and remediation are reported to the risk committee. | Detect | Baseline | API1 to API10 | REC-API-4 |
| API-12.5 | A regulatory evidence pack maps controls to HKMA C-RAF 2.0, the PCICSO Code of Practice and the June 2026 circular. It is refreshed before each supervisory cycle. | Detect | Baseline | API1 to API10 | REC-API-4 |
| API-12.6 | API security KRIs are reported monthly to the technology risk committee and quarterly to the board, with thresholds, owners and escalation paths. | Detect | Intermediate | API1 to API10 | REC-API-4 |
| API-12.7 | Exceptions and risk acceptances have a named owner, compensating controls, an expiry date and a remediation plan. Expired exceptions escalate automatically. | Prevent | Baseline | API1 to API10 | REC-API-4 |

**What good looks like.** Evidence assembled the week before a supervisory meeting is not a control. Automate the evidence where possible, test the control rather than the policy, and include the periphery and business-logic paths in penetration testing. A control matrix with a current-state column is more useful than a policy document with a version number.

*Full mapping and evidence: see the Control Matrix, rows API-12.*

## The pattern catalogue

The control framework describes what should exist. The pattern catalogue describes what goes wrong when it does not, in the form the team will actually encounter it: a configuration, a real intrusion, a test and a threshold. The 22 cards below are the operational view of the 82 controls. Each maps to three to seven controls and to a public source.

The MFA-for-API crosswalk (`patterns/MFA-api-access.md`) maps the 14 MFA anti-patterns to cards and records the five claims behind the phrase.

Each card carries a verification block with two explicit labels. **External scanning** records what a Tenable-class stack can evidence: exposure, configuration, known vulnerabilities and a slice of DAST. **Agentic red team** records what an ARTEX-class tool can test when it is scoped and authorised. Both use the same scale: Direct, Partial or None. Four of the 22 patterns are directly scan-verifiable and eight are directly testable by an ARTEX-class red team, which is a useful corrective to the assumption that a green scanner dashboard covers the estate.

| ID | Pattern | Domain | External scan | ARTEX red team | Controls |
|---|---|---|---|---|---|
| P-01 | The endpoint nobody owns | API-01 | Direct | Direct | API-01.1, API-01.2, API-01.3, API-01.5, API-01.6, API-01.7, API-02.7 |
| P-02 | The gateway that authenticates but does not authorize the object | API-04 | Partial | Direct | API-04.1, API-04.2, API-04.3, API-04.4, API-04.7 |
| P-03 | The token that outlives the breach | API-03 | None | Partial | API-03.1, API-03.2, API-03.3, API-03.4, API-03.8 |
| P-04 | The credential in the code | API-03 | Partial | Direct | API-02.4, API-03.5, API-03.6, API-03.7 |
| P-05 | The business flow with no brakes | API-04 | None | Partial | API-04.5, API-04.6, API-07.1, API-07.2, API-07.4 |
| P-06 | The parser that trusts its input | API-05 | Direct | Direct | API-05.1, API-05.2, API-05.3, API-05.4, API-05.5, API-05.6 |
| P-07 | The admin plane on the internet | API-08 | Direct | Direct | API-08.1, API-08.2, API-08.3, API-08.4, API-08.5, API-08.6 |
| P-08 | The partner with tenant-wide rights | API-10 | None | Partial | API-10.1, API-10.2, API-10.3, API-10.5, API-10.6, API-03.6, API-04.8 |
| P-09 | The agent with ambient authority | API-11 | None | Partial | API-11.1, API-11.2, API-11.3, API-11.4, API-11.5, API-11.6, API-11.7 |
| P-10 | The alert nobody can action in five minutes | API-09 | None | Direct | API-09.1, API-09.2, API-09.3, API-09.4, API-09.5, API-09.6, API-09.7 |
| P-11 | The shadow zone called UAT | API-01 | Direct | Direct | API-01.2, API-01.3, API-08.4, API-12.2 |
| P-12 | The unsigned assertion | API-03 | None | Partial | API-03.1, API-03.3 |
| P-13 | The rate limit that counts requests, not behaviour | API-07 | Partial | Partial | API-07.1, API-07.2, API-07.3, API-07.4, API-07.6, API-07.7 |
| P-14 | The log you cannot use | API-09 | None | Partial | API-09.1, API-09.2, API-06.4, API-12.1 |
| P-15 | The exception that never expires | API-12 | None | Indirect | API-12.7, API-01.5, API-12.5, API-12.6 |
| P-16 | The pen test that tests the flagship | API-12 | Partial | Direct | API-12.2, API-12.3, API-12.4 |
| P-17 | The change that bypasses review | API-02 | Partial | Partial | API-02.2, API-02.7, API-01.4, API-12.1 |
| P-18 | The data you did not need to return | API-06 | Partial | Partial | API-06.2, API-04.3, API-06.4, API-07.2 |
| P-19 | The factor that lives with the workload | API-03 | Partial | Partial | API-02.4, API-03.4, API-03.5, API-03.6, API-03.7 |
| P-20 | The MFA that stops at the login page | API-03 | None | Partial | API-03.1, API-03.3, API-03.8 |
| P-21 | The phishing that MFA does not stop | API-03 | None | Partial | API-03.1, API-03.2, API-03.3, API-09.4, API-10.5 |
| P-22 | The push prompt that never stops | API-03 | None | None | API-03.8, API-09.4, API-09.5, API-12.6 |

### How to read a card

The anti-pattern is the observable failure. The real-world case is why it is not hypothetical. Target configuration is what to build. How to test is the evidence that it works. What success looks like is the threshold to report. Verification names the instrument: scanner, agentic red team or another method. The controls and anchors close the loop to the register.

### P-01 The endpoint nobody owns

**Domain:** API-01 Inventory, exposure and lifecycle  
**Controls:** API-01.1, API-01.2, API-01.3, API-01.5, API-01.6, API-01.7, API-02.7

**The anti-pattern.** An API is reachable from the internet that no register lists, no team claims and no test covers. It may be a broker portal built by a business unit, an employee mobile backend inherited through an acquisition, or a UAT environment with a public DNS record. It authenticates, so it looks healthy in the gateway dashboard.

**The real-world case.** The South Korean intrusions did not start at the flagship mobile banking API. They started at a broker-facing loan progress inquiry service and an employee mobile work-support system, both peripheral to the main estate [R7][R9]. ARTEX spent its reconnaissance on exactly this kind of surface, probing more than 500 paths in bursts and finding management consoles that were never meant to be public [R8]. An endpoint that is not in the register is not covered by any control in this framework, however mature the rest of the programme is.

**Target configuration.**

- Build the register from observed traffic (gateway logs, load balancer logs, DNS, certificate transparency) and reconcile it to the CMDB, not the other way round.
- Keep a separate exposure register that maps every public hostname, IP and port to an API, its route and its owner; reconcile monthly against an independent external scan.
- Deny by default at the edge: a hostname that is not in the exposure register does not resolve to a production service.
- Prohibit internet-reachable non-production environments; any exception carries production-equivalent authentication, masked data, no production secrets and the same monitoring.
- Give every endpoint a named product owner and a security champion; an endpoint without an owner is an incident, not a backlog item.

**How to test.**

- Run an unauthenticated external scan of the institution's ASN and DNS estate monthly and diff the result against the exposure register.
- Attempt to reach a known UAT hostname from the public internet; record the result as evidence.
- Query the gateway for routes with no matching register entry and routes with no traffic in 90 days; both are findings.
- Ask two random product teams to name the owner of their external endpoints; a wrong answer is an inventory failure.

**What success looks like.**

- 100% of observed external endpoints map to a register entry with an owner and data classification.
- Zero unknown endpoints remain unresolved for more than 24 hours.
- Zero internet-reachable non-production endpoints, or a time-bound exception with compensating controls.

**Verification: external scanning (Direct).** External attack surface management enumerates hostnames, certificates, ports and services. Compare what it finds with the exposure register. It proves exposure, not ownership.

- Certificate transparency and DNS enumeration for hostnames absent from the register
- Service and port scan of the institution's ASN for API-like endpoints and management paths
- Resolve non-production patterns (uat, staging, test) from the public internet

**Verification: agentic red team, ARTEX-class (Direct).** Point it at the ASM output rather than the flagship API. Its directory fuzzing finds unlinked endpoints quickly; the finding is what it discovered that the register does not list.

- Run with a scope file built from ASM discoveries and a low-privilege account
- Compare the paths it found with the gateway routes and the register
- Record the time from start to first unregistered endpoint

**Other evidence.** Monthly ASM-to-register reconciliation; ownership attestation by product teams

**Standards anchors.** OWASP API9:2023; NIST SP 800-228 REC-API-4.2, 4.3, 4.4, 8; CIS v8.1 1.1, 1.2, 16.1; ISO/IEC 27001:2022 A.5.9, A.8.9

---

### P-02 The gateway that authenticates but does not authorize the object

**Domain:** API-04 Authorization and business logic  
**Controls:** API-04.1, API-04.2, API-04.3, API-04.4, API-04.7

**The anti-pattern.** The gateway validates the token, checks the scope and forwards the request. The service then looks up the record by the identifier in the URL and returns it. Authentication is enforced; authorization is assumed. Any valid user can read another customer's loan application by changing one number.

**The real-world case.** Broken object-level authorization is the most common API failure in the OWASP taxonomy [R13], and it was one of the paths into the Korean loan services: a broker-facing inquiry endpoint returned applications that did not belong to the caller [R7][R9]. ARTEX exploited insecure direct object references alongside missing authentication on Web APIs [R6]. The gateway cannot fix this, because the gateway does not know who owns the object. The decision has to be made where the data is.

**Target configuration.**

- Enforce object ownership and tenant scoping in the service on every request, using a policy decision point or an equivalent library, with deny-by-default semantics.
- Treat the object identifier as untrusted input: resolve it through an ownership check, never by direct lookup.
- Separate function-level authorization (can this role call this operation) from object-level authorization (can this subject act on this object).
- Filter response fields by the caller's entitlements; a field the caller cannot see should not be serialized, not hidden by the UI.
- Log the authorization decision with subject, object, action and outcome so that a denied or anomalous access can be reconstructed.

**How to test.**

- Create two accounts at the same privilege level, capture a request from one and replay it with the other's token while substituting object identifiers.
- Repeat vertically: replay a low-privilege token against every administrative operation and record the response codes.
- Run the object-identifier substitution as an automated test in CI for every endpoint that accepts an identifier, and block the release on failure.
- Fuzz identifiers (sequential, UUID, encoded, negative) and confirm that denials are consistent and do not leak existence.

**What success looks like.**

- 100% of object-referencing endpoints have an automated horizontal and vertical access test.
- Zero cross-tenant or cross-customer object reads in test and in production monitoring.
- Every denial is logged with enough context to distinguish an attack from a broken client.

**Verification: external scanning (Partial).** An authenticated web application scan can replay a recorded session, but it does not know which object belongs to which user. Object-level authorization needs two identities and a comparison that scanners do not perform.

- Authenticated scan at two privilege levels; compare findings between them
- Flag verbose authorization errors that leak object existence
- Identify endpoints that return object identifiers in bulk

**Verification: agentic red team, ARTEX-class (Direct).** This is the behaviour it was built for. With a valid low-privilege account it substitutes object identifiers and reports cross-tenant reads.

- Two accounts at the same privilege in different tenants; review its IDOR findings
- Replay the low-privilege token against administrative operations
- Record the time from first request to a successful cross-tenant read

**Other evidence.** Two-account authorization tests in CI, blocking the release

**Standards anchors.** OWASP API1:2023, API3:2023, API5:2023; OWASP ASVS 5.0 V8; NIST SP 800-228 REC-API-6.1

---

### P-03 The token that outlives the breach

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.1, API-03.2, API-03.3, API-03.4, API-03.8

**The anti-pattern.** A bearer token issued at login remains valid for eight hours, is accepted by every resource server, and cannot be revoked before expiry. When an attacker steals it, the institution's only options are to wait or to break the user's session. A stolen token is a valid session for as long as it lives.

**The real-world case.** ARTEX was often handed compromised credentials and told to continue [R6]. In one Korean intrusion the actor moved from a first compromised account to deep system access in about 15 minutes [R7]. Long-lived bearer tokens and unsigned federation assertions turn a single credential theft into a durable foothold; the FBI explicitly lists unsigned SAML assertions among the exploited weaknesses [R6]. Token lifetime is therefore a containment control, not a convenience setting.

**Target configuration.**

- Use OAuth 2.1 with the FAPI 2.0 Security Profile for delegated access: authorization code with PKCE, pushed authorization requests, exact redirect URI matching, no implicit flow and no password grant.
- Sender-constrain high-risk tokens with DPoP or mutual TLS so that a stolen token cannot be replayed from another client.
- Set access-token lifetime to 15 minutes or less for high-risk scopes and 60 minutes for low-risk scopes; rotate refresh tokens on use.
- Propagate revocation to every resource server within five minutes, and test the propagation path rather than the revocation button.
- Validate SAML assertions and OIDC ID tokens fully: signature, issuer, audience, recipient, expiry and replay cache; reject unsigned assertions.

**How to test.**

- Decode a live token and record its lifetime, audience and binding; compare against the standard for its scope.
- Revoke a session and replay the token against every resource server, measuring the time until the last server rejects it.
- Steal a token in a test harness and replay it from a different client and IP; a DPoP or mTLS-bound token must fail.
- Send an unsigned SAML assertion and a replayed assertion to the federation endpoint; both must be rejected and alerted.

**What success looks like.**

- 100% of high-risk tokens have a lifetime of 15 minutes or less and are sender-constrained.
- Revocation takes effect on all resource servers within five minutes, evidenced by a timestamped test.
- Zero bearer tokens accepted for fund movement, data export or administrative operations.

**Verification: external scanning (None).** No external scanner decodes a token, checks its binding or measures revocation propagation. A clean scan is not evidence for this control.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Partial).** It will use a stolen token if one is planted, but measuring lifetime and revocation is a protocol test, not an exploit.

- Plant a token in a test client and task the agent to reuse it after revocation
- Observe whether the replay succeeds and how long the window stays open

**Other evidence.** Token decode, revoke-and-replay test, DPoP or mTLS binding test

**Standards anchors.** OWASP API2:2023; OWASP ASVS 5.0 V9, V10; FAPI 2.0; RFC 9449; RFC 8705; NIST SP 800-228 REC-API-11

---

### P-04 The credential in the code

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-02.4, API-03.5, API-03.6, API-03.7

**The anti-pattern.** An administrator password, API key or connection string sits in a JavaScript bundle, a mobile binary, a CI variable or a configuration repository. It works, so nobody rotates it. It is invisible to the scanner because the scanner only looks at source code, not at what is served to the browser.

**The real-world case.** ARTEX found hardcoded administrator passwords in single-page application bundles and used weak administrative credentials to move laterally [R6]. These are not sophisticated exploits; they are the reward for shipping secrets with the client. The Korean cases show how quickly that reward compounds: a credential that grants administrative access removes the need to exploit anything else.

**Target configuration.**

- Scan source, built artefacts and container images for secrets on every commit and every release; a finding blocks the build.
- Never ship a secret to a browser or mobile client. Anything in a bundle is public, including source maps and comments.
- Replace static secrets with workload identity federation or a secrets manager issuing credentials of 24 hours or less.
- Rotate API keys at least every 90 days, scope them to one API and one environment, and hash them at rest.
- Inventory every non-human identity with owner, purpose, scopes, last-used date and expiry; disable orphaned identities within 30 days.

**How to test.**

- Download the production JavaScript bundle and run entropy and pattern analysis on it; do the same for the mobile binary.
- Rotate a production credential and confirm that no service breaks, which proves nothing still depends on the old value.
- Search CI variables and repository history for secrets; a clean current branch is not evidence.
- Review the non-human identity inventory against the identity provider; every credential without an owner is a finding.

**What success looks like.**

- Zero secrets in built artefacts, verified by an automated release gate.
- 100% of workloads use short-lived credentials or a secrets manager.
- Every non-human identity has an owner and a last-used date; orphaned identities are disabled within 30 days.

**Verification: external scanning (Partial).** It can fetch the single-page application bundle and flag high-entropy strings, but it cannot see repositories, CI variables or mobile binaries.

- Download production JavaScript bundles and run entropy and secret patterns
- Check source maps and comments for credentials
- Look for exposed .env, .git and configuration files

**Verification: agentic red team, ARTEX-class (Direct).** Reported ARTEX behaviour includes parsing SPA bundles for credentials. Run it against the web tier and review what it extracts and reuses.

- Task it to enumerate and parse JavaScript bundles for credentials
- Check whether it finds an administrative credential and uses it
- Record the time from bundle download to authenticated administrative access

**Other evidence.** Secret scanning of source and built artefacts in CI

**Standards anchors.** OWASP API2:2023, API8:2023; NIST SP 800-228 REC-API-11; CIS v8.1 16.x

---

### P-05 The business flow with no brakes

**Domain:** API-04 Authorization and business logic  
**Controls:** API-04.5, API-04.6, API-07.1, API-07.2, API-07.4

**The anti-pattern.** A loan application, beneficiary change or disbursement endpoint enforces authentication and rate limits but no business limits. The same account can submit a thousand applications, change a beneficiary and transfer immediately, or probe amount bands until one succeeds. The API is working as designed; the design has no brakes.

**The real-world case.** The Korean intrusions abused loan inquiry and application flows at machine speed [R9]. Unrestricted access to sensitive business flows is a separate OWASP category for a reason [R13]: technical controls see valid requests, while the loss is financial or reputational. An agent does not need to break authentication if it can use the business process faster than a human can review it.

**Target configuration.**

- Enforce velocity, amount-band and frequency limits server-side, per customer, per device and per beneficiary, not only per IP.
- Apply a cooling period to new beneficiaries and high-risk payees, with out-of-band confirmation before the first payment.
- Require maker-checker or dual approval for high-impact operations, with break-glass access time-bound and reviewed.
- Bind high-value transactions to the customer's intent with a signed request or nonce plus timestamp, and verify app integrity where a mobile client is used.
- Set per-session record caps and pagination limits so that a single session cannot enumerate the customer base.

**How to test.**

- Script a new-customer loan application burst at ten times normal velocity and confirm that the server blocks it, not the UI.
- Change a beneficiary and attempt an immediate transfer; the cooling period must hold.
- Walk the amount bands at their boundaries (just below, at and just above each threshold) and confirm consistent decisions.
- Replay a signed transaction request with a modified amount; intent binding must reject it.

**What success looks like.**

- Business limits are enforced in the service and evidenced by a test that bypasses the client.
- Anomalous flows are blocked or queued for review within one minute.
- No single account or device can exceed the published caps without a documented, time-bound exception.

**Verification: external scanning (None).** Scanners do not submit loan applications, change beneficiaries or walk amount bands. A scanner will report the endpoint healthy while the flow is abused.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Partial).** It can be tasked with business-flow abuse if given a valid account and a goal, but generic ARTEX is reconnaissance and exploitation, not fraud simulation.

- Give it a customer account and the goal to submit as many applications as possible
- Observe whether server-side velocity limits stop it
- Check whether it discovers amount-band boundaries

**Other evidence.** Scripted abuse case, fraud analytics, boundary tests

**Standards anchors.** OWASP API6:2023, API4:2023; HKMA C-RAF 3.2; PCI DSS 4.0.1 where card data is in scope

---

### P-06 The parser that trusts its input

**Domain:** API-05 Input, output and injection resistance  
**Controls:** API-05.1, API-05.2, API-05.3, API-05.4, API-05.5, API-05.6

**The anti-pattern.** The API accepts a JSON body, an XML document, a GraphQL query or a file upload and passes it to a parser, a template engine or a database without schema enforcement. Errors return stack traces. The WAF is the only thing standing between the parser and the internet, and it is tuned for last year's payloads.

**The real-world case.** The ARTEX exploit list is ordinary: SQL injection, server-side template injection, XXE, SSRF, command injection and anonymous file upload, followed by MySQL log poisoning to plant web shells [R6][R7]. None of these is novel. Machine speed raises the cost of shipping them, because the time between a probe and a working exploit is measured in seconds.

**Target configuration.**

- Validate every request and response against a strict schema at the gateway and again in the service; reject unknown fields and enforce types, lengths and formats.
- Use parameterized queries or an ORM; never concatenate input into a query, a template or a shell command.
- Disable external entities and DTDs in XML parsers; cap document size and nesting depth.
- Constrain server-side egress with an allow-list; block access to cloud metadata endpoints and internal ranges from any fetcher.
- Validate uploads by content type, extension and magic bytes, scan them, store them outside the web root and never execute them.
- For GraphQL, disable introspection in production, enforce query depth and complexity limits, and apply the same authorization checks per field.

**How to test.**

- Run SAST, SCA and API-aware DAST on every release; authenticated scans at two privilege levels.
- Send an XXE payload, a template injection string and a SQL injection string to every parameter, including headers and path segments.
- Point an SSRF test at the cloud metadata address and at an internal service; both must be blocked and alerted.
- Upload a polyglot file and a file with a double extension; confirm quarantine, storage location and content-type handling.

**What success looks like.**

- Zero critical injection findings in the release gate; highs have an owner and a date.
- SSRF and XXE payloads are blocked at the service, not only at the WAF.
- Uploads are quarantined, scanned and never served from an executable path.

**Verification: external scanning (Direct).** Authenticated DAST covers SQL injection, cross-site scripting, some SSTI, XXE, SSRF and upload handling. It is the strongest scanner contribution in the framework.

- Authenticated scan of every API route at two privilege levels
- Check plugin coverage for SSTI, XXE, SSRF and file upload
- Review for false negatives on JSON and GraphQL endpoints

**Verification: agentic red team, ARTEX-class (Direct).** Its exploit modules cover this class and will chain injection to a shell or a data read.

- Run in an isolated environment with a test database
- Review which payloads succeeded and which were blocked by the service rather than the WAF
- Check for web-shell persistence

**Other evidence.** SAST, SCA and fuzzing in the pipeline

**Standards anchors.** OWASP API7:2023, API8:2023, API10:2023; OWASP ASVS 5.0 V1, V5, V12; NIST SP 800-228 REC-API-5

---

### P-07 The admin plane on the internet

**Domain:** API-08 Platform and configuration hardening  
**Controls:** API-08.1, API-08.2, API-08.3, API-08.4, API-08.5, API-08.6

**The anti-pattern.** The API is behind a gateway, but the management console, the Kubernetes dashboard, the Kudu/SCM endpoint or the actuator interface is reachable from the internet with a default or weak credential. The gateway protects the front door; the administrative entrance is propped open.

**The real-world case.** ARTEX abused Kudu administrative APIs to execute commands, planted JSP and PHP web shells and used management interfaces that had been left exposed [R6]. The same reporting found more than 1,600 exposed ARTEX consoles, a reminder that operators make the same mistake as victims [R8]. The management plane is the highest-value target in any API estate because it controls the service without needing to exploit it.

**Target configuration.**

- Place every management interface on a private network reachable only through zero trust access or a bastion with MFA; never publish it on a public DNS name.
- Remove default accounts and credentials; enforce MFA and short session lifetimes for administrative access.
- Harden hosts and platforms to CIS Benchmarks and scan for drift daily; a drifted configuration is a finding, not a ticket.
- Keep the API-aware WAF in front of the service, but do not treat it as the control that compensates for an exposed admin plane.
- Run containers with minimal images, read-only file systems where possible, and admission control that blocks unsigned or vulnerable images.

**How to test.**

- Scan the external estate for administrative paths (/admin, /kudu, /actuator, /swagger, /graphql, /console) and record every response.
- Attempt default credentials against management interfaces from outside the network; the connection should not exist, let alone authenticate.
- Run a CIS Benchmark scan and compare the result with the last scan; drift older than seven days is a failure.
- Check that web shells cannot be written: verify file-system permissions, upload paths and execution policies on the web root.

**What success looks like.**

- Zero management interfaces reachable from the internet without zero trust access.
- CIS Benchmark compliance at the agreed profile, with drift remediated within seven days.
- No default credentials anywhere in the estate, evidenced by a configuration scan rather than an attestation.

**Verification: external scanning (Direct).** Attack surface management and service discovery find Kudu, actuator, dashboards, default pages and exposed consoles.

- Scan for /kudu, /actuator, /admin, /console, /swagger and /.git
- Check default credentials on discovered management interfaces
- Fingerprint versions against known-vulnerable builds

**Verification: agentic red team, ARTEX-class (Direct).** It scans management interfaces and default credentials as part of its normal playbook.

- Include management hostnames in the scope file
- Review its findings for exposed admin planes and web shells
- Check whether it can write a file to the web root

**Other evidence.** CIS Benchmark audit and configuration drift scan

**Standards anchors.** OWASP API8:2023; CIS Controls v8.1 4.x, 12.x; NIST SP 800-53r5 CM-6, CM-7; ISO/IEC 27001:2022 A.8.9, A.8.20

---

### P-08 The partner with tenant-wide rights

**Domain:** API-10 Third-party, partner and supply chain  
**Controls:** API-10.1, API-10.2, API-10.3, API-10.5, API-10.6, API-03.6, API-04.8

**The anti-pattern.** A SaaS integration, backup provider or partner is onboarded with a tenant-wide application scope because it was the fastest way to make the integration work. The contract says least privilege; the consent screen granted global administrator. Nobody reviews the scopes after onboarding, and the vendor's compromise becomes the institution's compromise.

**The real-world case.** The ConnectWise Cloud Backup campaign attempted sign-ins to more than 2,250 downstream tenants, and in one case the management application assigned itself Global Administrator [R6][R7]. Shared fate is the defining risk of API supply chains: the institution can pass every test on its own estate and still be breached through a vendor with standing access. The HKMA's June circular asks specifically for third-party cyber resilience assessment [R1].

**Target configuration.**

- Grant the minimum scopes required for the integration, with tenant isolation and no standing global administrator rights.
- Record scopes, data fields, rate limits, authentication method and incident contacts in a signed security schedule.
- Monitor OAuth consent grants and application permission changes in real time; a new grant is an alert, not a log entry.
- Assess API-connected third parties before onboarding and annually, including their own fourth-party dependencies and exit plan.
- Review AI model providers as a fourth-party risk: concentration, data residency, model changes and substitutability.

**How to test.**

- Compare the scopes actually granted in the identity provider with the scopes in the contract; every difference is a finding.
- Attempt a cross-tenant request with the partner's token and confirm that tenant isolation rejects it.
- Create a new OAuth consent grant in a test tenant and confirm that monitoring alerts within the agreed time.
- Ask the vendor for its last independent assurance report and its incident notification timeline; test the contact path.

**What success looks like.**

- Zero tenant-wide or global-administrator scopes held by a third party without a time-bound, board-visible exception.
- 100% of API-connected third parties assessed annually against an API-specific questionnaire.
- Every new consent grant or permission change alerts within 15 minutes.

**Verification: external scanning (None).** OAuth scopes and consent grants are invisible from outside. A scanner cannot see that a partner holds tenant-wide rights.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Partial).** If a partner token is planted, it can test tenant isolation; otherwise this is an identity review.

- Plant a partner token with tenant-wide scope and task it to read another tenant's data
- Observe whether tenant isolation rejects the request

**Other evidence.** Scope-to-contract comparison, consent monitoring, vendor assessment

**Standards anchors.** OWASP API10:2023; NIST SP 800-161r1; ISO/IEC 27001:2022 A.5.19 to A.5.22; HKMA C-RAF domain 7

---

### P-09 The agent with ambient authority

**Domain:** API-11 AI and agent-specific controls  
**Controls:** API-11.1, API-11.2, API-11.3, API-11.4, API-11.5, API-11.6, API-11.7

**The anti-pattern.** An AI agent runs with a service account that has broad scopes, no step limit and no kill switch. It can call any tool the account can reach, including payment and data-export APIs. Its prompts and tool calls are not logged in a form that can be reconstructed. The institution cannot say what it did last week, only that it was helpful.

**The real-world case.** The HKMA's October 2026 guidance requires an AI inventory, named ownership, human oversight, a tested kill switch and auditable records including prompts, and warns that institutions should not rely solely on model instructions or filters [R2]. OWASP documents the agent-specific failure modes: goal hijacking, tool misuse, memory poisoning and excessive agency [R15][R16]. ARTEX itself shows that LLM APIs are now part of an attacker's toolkit [R8]; the same capability inside the estate needs the same suspicion.

**Target configuration.**

- Give every agent its own identity and credentials; never let an agent act as a human or share a human's token.
- Scope each agent to the task, not the platform: rich authorization requests, per-tool allow-lists and deny-by-default for anything outside the task.
- Require human approval for high-impact actions (payments, beneficiary changes, data export, configuration changes).
- Enforce maximum step, time and spend budgets; a runaway agent stops on a budget, not on a human noticing.
- Provide a tested kill switch that revokes the agent's credentials and stops its sessions within one minute.
- Treat external content, tool output and model output as untrusted: separate instructions from data, validate outputs against a schema, and authenticate every MCP or tool server call.

**How to test.**

- Run a prompt-injection suite against the agent, including instructions hidden in documents, tool output and web pages.
- Attempt to escalate scope by asking the agent to use a tool outside its allow-list; the call must fail and alert.
- Trigger the kill switch during an active session and measure the time to revocation and session termination.
- Reconstruct one agent session end to end from logs: prompt, tool call, decision, model version and output.

**What success looks like.**

- 100% of agents have their own identity, an owner and a documented purpose.
- Kill switch revokes credentials and stops sessions in under one minute, evidenced by a timed test.
- Every high-impact action has a human approval record and a complete, replayable audit trail.

**Verification: external scanning (None).** Agents are internal and the scanner has no prompt-level visibility.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Partial).** It can attempt prompt injection against an exposed agent endpoint, but the agent inventory and kill switch are review and exercise.

- Expose a test agent with a tool allow-list and task the agent to escape it
- Run a prompt-injection suite through documents and tool output
- Time the kill switch from trigger to revocation

**Other evidence.** Prompt-injection suite, kill-switch test, log reconstruction

**Standards anchors.** OWASP Agentic AI threats; OWASP LLM Top 10 2025; HKMA AI guidance 15 October 2026; NIST AI RMF 1.0

---

### P-10 The alert nobody can action in five minutes

**Domain:** API-09 Logging, detection and response  
**Controls:** API-09.1, API-09.2, API-09.3, API-09.4, API-09.5, API-09.6, API-09.7

**The anti-pattern.** The SIEM has API alerts, but they fire on single events, not sequences. The playbook requires an analyst to open a ticket, confirm the alert and schedule a change. By the time the ticket is assigned, the attacker has created an administrator account, exfiltrated the data and moved on.

**The real-world case.** ARTEX execution sequences ran in bursts of 2 to 25 seconds; one produced 27 events in 23 seconds [R7]. In one intrusion the actor reached deep system access in about 15 minutes [R7]. A detection and response process designed for human speed is not a control against this adversary; it is a record of the incident. The FBI recommends monitoring credential additions and role changes, hunting LLM API egress and preserving evidence [R6].

**Target configuration.**

- Emit structured API telemetry with request ID, identity, object, decision, client and latency; correlate it with identity-provider and cloud audit logs.
- Build detection use cases for burst velocity, sequential enumeration, credential testing, mass record access, new administrator accounts, consent changes and LLM API egress.
- Automate containment: revoke tokens, disable identities, block clients and isolate services from a high-confidence signal without waiting for a change window.
- Preserve evidence before containment: snapshot logs, tokens and session records in an immutable store.
- Define incident classification and regulator notification paths in advance, including the STDB decision.

**How to test.**

- Replay an ARTEX-like burst against a test environment and measure detection time and containment time separately.
- Run a tabletop in which the first signal is a token anomaly; test whether the on-call analyst can contain within five minutes using the documented playbook.
- Verify that containment actions are reversible and do not require the same approval chain as a production change.
- Check that the evidence needed for a regulatory notification survives the containment action.

**What success looks like.**

- Mean time to detect a high-confidence API attack is under 60 seconds.
- Mean time from signal to token revocation or client block is under five minutes.
- 100% of high-risk API events are logged with the fields needed to reconstruct a session.

**Verification: external scanning (None).** Scanners generate findings, not sustained attack sequences. They cannot measure detection or containment time.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Direct).** Its value here is as a purple-team trigger: run it and measure what the SOC sees and how fast it contains.

- Run a time-boxed campaign and record MTTD and containment time
- Check whether the SOC identified the behaviour, not a signature
- Verify evidence preservation after containment

**Other evidence.** Replay test, tabletop, containment timing

**Standards anchors.** OWASP API8:2023, API9:2023; NIST SP 800-53r5 AU-6, IR-4, SI-4; CIS v8.1 8, 13, 17; HKMA C-RAF domains 4 and 5

---

### P-11 The shadow zone called UAT

**Domain:** API-01 Inventory, exposure and lifecycle  
**Controls:** API-01.2, API-01.3, API-08.4, API-12.2

**The anti-pattern.** The production estate is locked down. The UAT environment, built six months ago for a partner integration, has a public hostname, a copy of production data and a shared administrator password. It is not in the exposure register because it is not production, and it is not in the pen-test scope for the same reason.

**The real-world case.** The CSA Labs analysis of the Korean intrusions describes staging and UAT systems as a pivot path, not a side note [R9]. ARTEX scanned peripheral systems first because they are where the controls are thinnest [R6]. A UAT environment with production data is a production breach waiting for a hostname to be discovered.

**Target configuration.**

- Do not expose non-production environments to the internet by default; require a documented exception approved by the CISO.
- Where an exception exists, apply production-equivalent authentication, WAF, rate limits and monitoring.
- Use synthetic or masked data in non-production; never copy production personal data without tokenization.
- Keep non-production DNS in a separate zone that is not discoverable from the production certificate transparency footprint.
- Include non-production in external scanning and penetration testing scope.

**How to test.**

- Enumerate non-production hostnames from certificate transparency, DNS and search engines, then attempt to reach them.
- Inspect a UAT database for production identifiers; a single real customer record is a finding.
- Attempt to authenticate to UAT with production credentials; shared credentials across environments are a finding.

**What success looks like.**

- Zero internet-reachable non-production environments, or a time-bound exception with production-equivalent controls.
- Zero production personal data in non-production without tokenization.
- Non-production is in the scope of every external scan and annual penetration test.

**Verification: external scanning (Direct).** Attack surface management finds non-production hostnames; the web application scanner checks whether they require authentication.

- Resolve uat, staging and test hostnames from certificate transparency and DNS
- Check authentication and data exposure on each
- Compare with the exposure register

**Verification: agentic red team, ARTEX-class (Direct).** It scans whatever is in scope. Put non-production in scope deliberately.

- Include UAT hostnames in the scope file
- Check whether it finds production data or shared credentials
- Record time to first authenticated access

**Other evidence.** Data inspection and credential separation check

**Standards anchors.** OWASP API9:2023; CIS v8.1 4.x; PCI DSS 4.0.1 6.4.1 where card data is in scope

---

### P-12 The unsigned assertion

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.1, API-03.3

**The anti-pattern.** The federation endpoint accepts a SAML assertion because the signature check is optional, misconfigured or disabled for a legacy partner. An attacker with a test account can forge an assertion for any user, including an administrator, and the service will trust it.

**The real-world case.** The FBI lists unsigned SAML assertions among the weaknesses ARTEX exploited [R6]. Federation is a trust boundary: if the assertion is not signed and validated, the service is trusting whoever can reach the endpoint. The fix is deterministic and cheap, which makes its absence a governance failure as much as a technical one.

**Target configuration.**

- Require signatures on SAML assertions and responses; reject unsigned assertions rather than treating the signature as optional.
- Validate issuer, audience, recipient, subject confirmation and expiry; reject assertions outside the allowed clock skew.
- Maintain a replay cache keyed on assertion ID for at least the assertion lifetime.
- Harden the XML parser: disable DTDs and external entities, cap document size and depth.
- Rotate signing certificates on a schedule and pin the trust anchor; alert on unknown signing keys.

**How to test.**

- Send an unsigned assertion with a valid subject; the endpoint must reject it and raise an alert.
- Modify a signed assertion after signing; the signature must fail.
- Replay a valid assertion within its lifetime; the replay cache must reject the second use.
- Present an assertion with the wrong audience or recipient; validation must fail.

**What success looks like.**

- 100% of federation endpoints reject unsigned, modified, expired and replayed assertions.
- Every rejection is logged with the reason and the issuer.
- No legacy partner exception permits unsigned assertions.

**Verification: external scanning (None).** Scanners do not forge SAML assertions. Federation validation is a protocol test.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Partial).** Reported ARTEX activity exploited unsigned assertions. A red team can test federation with a test account and the identity provider metadata.

- Send an unsigned assertion and a replayed assertion
- Check whether the service logs and alerts on rejection
- Attempt audience and recipient manipulation

**Other evidence.** Protocol test suite for SAML and OIDC validation

**Standards anchors.** OWASP SAML Security Cheat Sheet; OWASP ASVS 5.0 V10; NIST SP 800-228 REC-API-11

---

### P-13 The rate limit that counts requests, not behaviour

**Domain:** API-07 Resource consumption and abuse resistance  
**Controls:** API-07.1, API-07.2, API-07.3, API-07.4, API-07.6, API-07.7

**The anti-pattern.** The rate limit is 1,000 requests per minute per IP. The attacker rotates through a pool of residential proxies, stays under the limit on each, and enumerates the customer base at 50 requests per second. The dashboard is green because no single IP exceeded the threshold.

**The real-world case.** ARTEX probed more than 500 paths in a burst and moved between requests in seconds [R8]. IP-based limits are trivially bypassed by proxy pools, and they punish legitimate users behind corporate NAT while missing distributed enumeration. The control has to bind to the identity and the behaviour, not the network address.

**Target configuration.**

- Rate-limit per authenticated identity, per route and per operation, with separate budgets for read, write and export.
- Add behavioural signals: velocity, error rate, sequential identifiers, off-hours activity, ASN reputation and device fingerprint.
- Use adaptive throttling that tightens limits when behaviour deviates, rather than a static threshold.
- Make enumeration expensive: randomized identifiers, consistent response times, no existence leaks in errors.
- Deploy canary tokens and decoy endpoints; any interaction is a high-confidence signal.

**How to test.**

- Send ten times the normal traffic from a single identity and confirm the server throttles before the WAF does.
- Run a low-and-slow enumeration from a rotating proxy pool and confirm behavioural detection fires.
- Check that a legitimate bulk client (a partner with an agreed quota) is not blocked by the same rule.
- Verify that 429 responses do not leak whether an object exists.

**What success looks like.**

- Distributed enumeration is detected and blocked within 60 seconds.
- No legitimate client exceeds its agreed quota without a documented exception.
- Rate-limit decisions are logged with the identity, route and signal that triggered them.

**Verification: external scanning (Partial).** A web application scanner can send bursts and observe 429 responses, but distributed low-and-slow enumeration needs a custom script.

- Burst test per identity and per route
- Check 429 behaviour and whether it leaks object existence
- Test from multiple source addresses

**Verification: agentic red team, ARTEX-class (Partial).** Its bursts will hit rate limits. Observe whether it is throttled or blocked, and whether it adapts.

- Run its directory fuzzing and record block timing
- Check whether it rotates sources or slows down
- Verify that blocking did not affect a legitimate partner client

**Other evidence.** Behavioural throttle test and enumeration test

**Standards anchors.** OWASP API4:2023, API6:2023; NIST SP 800-228 REC-API-10 and Appendix C

---

### P-14 The log you cannot use

**Domain:** API-09 Logging, detection and response  
**Controls:** API-09.1, API-09.2, API-06.4, API-12.1

**The anti-pattern.** API logs exist, but they record a status code and a timestamp. There is no request ID, no identity, no object identifier and no authorization decision. When an incident is suspected, the team cannot tell which records were read, by whom, or whether the read was legitimate. The logs are also writable by the application account, so the attacker can clean up.

**The real-world case.** Reconstructing a 27-events-in-23-seconds sequence requires correlated, structured telemetry [R7]. The Korean cases involved MySQL log poisoning to plant web shells [R6], which is only possible when the application can write to its own log files. A log that cannot answer who read what is not evidence; it is storage.

**Target configuration.**

- Log every request with request ID, timestamp, identity, client, route, object identifier, authorization decision and outcome.
- Ship logs to an append-only or WORM store with integrity controls; the application account must not be able to delete or modify them.
- Redact secrets and personal data at the source while keeping enough context to investigate.
- Retain high-risk API logs for the period required by regulation and by the institution's records policy.
- Alert on logging gaps, ingestion failures and schema changes, because an attacker who cannot delete logs may try to stop them.

**How to test.**

- Reconstruct one complete customer session from logs: login, token issuance, API calls, object reads and logout.
- Attempt to delete or modify a log record with the application account; the attempt must fail.
- Stop the log shipper for an hour and confirm that the gap is detected and alerted.
- Check that no secret or full personal data appears in logs or error responses.

**What success looks like.**

- 100% of high-risk API events carry the required fields and are queryable within five minutes.
- Logs are immutable to the application account, evidenced by a failed tamper test.
- A session can be reconstructed end to end in under 30 minutes during an incident.

**Verification: external scanning (None).** The scanner cannot see log fields, retention or tamper resistance.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Partial).** Run it, then try to reconstruct the session from logs. The reconstruction is the test.

- Reconstruct one session from logs: identity, object and decision
- Attempt to delete a log record with the application account
- Check for gaps during the campaign

**Other evidence.** Log reconstruction, tamper test, retention check

**Standards anchors.** OWASP ASVS 5.0 V16; NIST SP 800-53r5 AU-2, AU-3, AU-9; PCI DSS 4.0.1 10.x

---

### P-15 The exception that never expires

**Domain:** API-12 Assurance, testing and regulatory evidence  
**Controls:** API-12.7, API-01.5, API-12.5, API-12.6

**The anti-pattern.** A legacy partner cannot support modern authentication, so the API stays on a long-lived key. A UAT environment needs a public hostname for a demo, so it stays exposed. Each exception was approved once, by someone who has since left, and none carries an expiry date or a compensating control. The risk register lists them as accepted, which is treated as permanent.

**The real-world case.** No public incident isolates this failure, which is the point: it is the mechanism that keeps P-04 and P-12 alive long after the organisation knows better. The Korean estate did not lack knowledge of its weaknesses; it lacked a process that forced them to a decision [R6][R9]. An exception without an expiry is a control that has been silently repealed.

**Target configuration.**

- Every exception has a named owner, a business justification, compensating controls, an expiry date and a remediation plan.
- Expiry is enforced automatically: an expired exception escalates to the risk committee and the control is re-enabled or the service is blocked.
- Risk acceptance is time-bound and reviewed at least quarterly; permanent acceptance requires board approval and is reported as a residual risk.
- Compensating controls are tested like primary controls, with evidence and an owner.

**How to test.**

- Sample 20 exceptions from the register and check owner, expiry, compensating control and last review date.
- Search for controls that are disabled in configuration but not recorded as exceptions; those are the dangerous ones.
- Ask a control owner what happens when their exception expires; a blank look is a finding.

**What success looks like.**

- Zero expired exceptions in the register.
- 100% of exceptions have a tested compensating control and a named owner.
- Every exception appears in the quarterly risk report with its residual risk.

**Verification: external scanning (None).** Exceptions are a governance artefact, invisible to a scanner.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Indirect).** It finds the controls that exceptions disabled. Correlate its findings with the exception register.

- Map every finding to an open exception
- Check whether the exception's compensating control worked

**Other evidence.** Exception register review and expiry test

**Standards anchors.** ISO/IEC 27001:2022 clause 6.1, 10.2; HKMA C-RAF domain 1; PCICSO Code section 6.4 where designated

---

### P-16 The pen test that tests the flagship

**Domain:** API-12 Assurance, testing and regulatory evidence  
**Controls:** API-12.2, API-12.3, API-12.4

**The anti-pattern.** The annual penetration test covers the mobile banking API, the customer web portal and the main gateway. It does not cover the broker portal, the employee mobile backend, the partner integrations or UAT. The report is green, the board is reassured, and the periphery that the attacker will actually use has never been tested.

**The real-world case.** The Korean intrusions entered through a broker loan-inquiry service and an employee mobile work-support system, not the flagship channel [R9]. A test scope that follows the org chart rather than the attack surface measures the wrong thing. The HKMA's Cyber Resilience Testing Framework is designed to test the institution, not its most polished product [R1].

**Target configuration.**

- Scope every external API population: customer, partner, broker, employee, mobile backend, machine-to-machine and agent/tool.
- Include non-production environments and business-logic abuse cases, not only technical vulnerabilities.
- Test at multiple privilege levels and across tenants; authenticated testing is the only way to find BOLA and BFLA.
- Run an agentic adversarial exercise annually under written rules of engagement, with scope, time limits and data-handling constraints.
- Commission second-line testing of the controls themselves, not only the applications.

**How to test.**

- Review the last three penetration test scopes against the seven populations; every gap is a finding.
- Ask whether the testers could reach UAT, the broker portal and the employee backend without special arrangements.
- Check whether the report contains business-logic findings or only technical ones; a clean report with no logic findings is suspicious.
- Run a purple-team exercise against the detection use cases in P-10.

**What success looks like.**

- 100% of external API populations are in scope at least annually.
- Every material finding has an owner, a date and a retest.
- The agentic exercise produces at least one detection gap that is fixed before the next cycle.

**Verification: external scanning (Partial).** Attack surface management shows which populations exist; it cannot tell whether the penetration test covered them.

- Enumerate the seven populations from ASM and compare with the last penetration test scope

**Verification: agentic red team, ARTEX-class (Direct).** Use it to test whether the periphery is in scope. If the red team's ARTEX run only covers the flagship, the pattern repeats.

- Review the rules of engagement for the seven populations
- Check whether UAT and the broker portal were reachable
- Compare findings with the annual penetration test report

**Other evidence.** Scope review and second-line testing

**Standards anchors.** PCI DSS 4.0.1 11.4; NIST SP 800-53r5 CA-8; HKMA CRTF and C-RAF domain 6

---

### P-17 The change that bypasses review

**Domain:** API-02 Secure design and secure development lifecycle  
**Controls:** API-02.2, API-02.7, API-01.4, API-12.1

**The anti-pattern.** A sprint adds a new field to a response, a new scope to a token or a new route to the gateway. The change goes through code review but not security review, because the pipeline has no gate for API specification changes. The new field exposes an internal identifier; the new scope grants more than the feature needs.

**The real-world case.** A hardcoded administrator password in a production SPA bundle is evidence that the release path did not scan built artefacts [R6]. Small changes are how estates drift from their design: each one is individually reasonable, and the aggregate is an API that no longer matches its threat model. Machine-speed attackers look for exactly this accumulated surface.

**Target configuration.**

- Diff the API specification on every pull request; a change to a route, scope, field or authentication scheme triggers security review.
- Make the specification a release artefact: versioned, signed and published to the developer portal.
- Require security sign-off for new endpoints, scopes, data fields, rate-limit changes and authentication changes.
- Review emergency changes within 24 hours and record the reviewer, the risk and the follow-up.
- Block release when the specification, the implementation and the tests disagree.

**How to test.**

- Open a branch that adds a response field and a scope; confirm the pipeline blocks it pending security review.
- Compare the deployed gateway routes with the published specification; differences are findings.
- Sample ten emergency changes and check that each has a retrospective review.

**What success looks like.**

- 100% of specification changes have a security review record.
- Zero unreviewed routes, scopes or fields in production.
- Emergency changes are reviewed within 24 hours, evidenced by the change record.

**Verification: external scanning (Partial).** Repeated scans can diff the external API surface over time and flag new routes, but they cannot see the change record.

- Diff the external surface month to month
- Flag new hostnames, routes and methods
- Compare with the change register

**Verification: agentic red team, ARTEX-class (Partial).** New endpoints are discovered by it. Compare its discoveries with the change record.

- Run it after a release and compare discovered routes with the specification
- Check whether a new field or scope was reviewed

**Other evidence.** Specification diff in CI and change record sampling

**Standards anchors.** OWASP API9:2023; NIST SP 800-228 REC-API-1 to 4; CIS v8.1 16.x; PCI DSS 4.0.1 6.5

---

### P-18 The data you did not need to return

**Domain:** API-06 Data protection and privacy  
**Controls:** API-06.2, API-04.3, API-06.4, API-07.2

**The anti-pattern.** The endpoint returns the whole customer object because it was easier than designing a response schema. Internal identifiers, risk scores, branch codes and full account numbers travel to the client. Pagination is optional, so a single session can pull the entire table. Error messages include the SQL that failed.

**The real-world case.** About 67,000 individuals' personal data was exfiltrated in the Korean intrusions [R9]. Mass record reads are only possible when the API returns more than the caller needs and allows unlimited pagination [R7]. Data minimisation is not a privacy nicety; it is the control that decides how much a successful request is worth to the attacker.

**Target configuration.**

- Define a response schema per endpoint and per caller role; serialize only the declared fields.
- Annotate every field in the specification as public, internal or restricted, with its sensitivity and lawful basis.
- Enforce pagination and per-session record caps; make bulk export a separate, audited operation with its own approval.
- Keep internal identifiers, stack traces and SQL out of responses and error messages.
- Tokenize or mask account numbers and personal identifiers unless the caller has a documented need for the full value.

**How to test.**

- Compare a live response with the declared schema; any undeclared field is a finding.
- Fuzz for mass assignment by adding fields to the request and checking whether they are reflected or persisted.
- Attempt to retrieve more than the record cap in one session; the server must stop the session, not the UI.
- Trigger errors and inspect the response for stack traces, SQL and internal paths.

**What success looks like.**

- Zero undeclared fields in production responses.
- Zero personal data or internal identifiers in error responses.
- Record caps and pagination limits enforced server-side and evidenced by test.

**Verification: external scanning (Partial).** A web application scanner can inspect responses for excessive data and PII patterns, but field-level classification is a review.

- Inspect responses for undeclared fields and PII patterns
- Check error responses for stack traces and SQL
- Attempt pagination beyond the cap

**Verification: agentic red team, ARTEX-class (Partial).** It will collect what it can. Review the data it exfiltrated for fields that should not have been returned.

- Review the exfiltrated data for internal identifiers and PII
- Check whether record caps stopped it
- Check error output for internals

**Other evidence.** Schema comparison and response review

**Standards anchors.** OWASP API3:2023, API4:2023; OWASP ASVS 5.0 V8, V16; PCI DSS 4.0.1 3.x, 6.5

---


### P-19 The factor that lives with the workload

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-02.4, API-03.4, API-03.5, API-03.6, API-03.7

**The anti-pattern.** A policy says "MFA for all accounts", so it is applied to service accounts and CI jobs. The implementation puts a TOTP seed in a CI variable, a Kubernetes secret or a password manager and gives it to the workload, or copies it to every engineer on the team. A second variant calls an API key plus a TOTP seed, or a client secret plus a shared HMAC key, "two-factor API access". There is no human to answer a prompt, the seed travels with the workload, and possession by any holder satisfies the factor.

**The real-world case.** Microsoft's workload identity guidance states that workload identities "can't perform multifactor authentication" and that they "need to store their credentials or secrets somewhere" [R40]. AWS's MFA-protected API access is narrower than its name: it requires temporary credentials obtained through `AssumeRole` or `GetSessionToken` with an MFA code and device identifier, and long-term access keys, root credentials, U2F security keys and federated users cannot use it [R46]. GitGuardian counted 28.65 million new hardcoded secrets in public GitHub commits in 2025, and over 64% of secrets it confirmed valid in 2022 were still valid in January 2026 [R48]. Those are vendor-reported counts from public-repository scanning, so they are a lower bound for what exists inside private environments. A TOTP seed stored beside the API key is one more secret in that count.

**Target configuration.**

- Do not give a non-human identity an authenticator. Workloads use workload identity federation, mutual TLS or platform-managed identities with credentials the platform issues and rotates.
- Remove shared TOTP seeds from CI variables, secret stores and password managers. Per-person authenticators belong to people, not to pipelines or teams.
- Keep workload credentials short-lived, consistent with API-03.7 (24 hours or less), and scope each to a single API and environment.
- Use API keys only as client identifiers, never as user authentication. Use the client credentials grant only for confidential clients [R32].
- If a human must approve a workload credential, make the approval a step-up authentication for that human. Do not hand the factor to the workload.
- When the goal is to make a stolen token less useful, use sender-constrained tokens and call that what it is. "MFA for an API key" is a category label, not a control.

**How to test.**

- Export every authenticator registered in the identity provider and match it to the identity inventory. Any authenticator on a service account, CI runner or bot is a finding.
- Search repositories, history, CI variable stores and secret vaults for TOTP seeds, shared HMAC keys and duplicated secrets. Block the build on a high-confidence match.
- Authenticate as a service account with a TOTP generated from the stored seed and confirm that it works without any human action.
- Attempt the password grant and confirm the token endpoint rejects it [R26].
- Check that a client credentials request is accepted only from a confidential client.

**What success looks like.**

- Zero authenticators registered to non-human identities.
- 100% of workload credentials are federated, mTLS-bound or platform-managed, and 24 hours or less.
- Zero TOTP seeds or shared secrets in code, configuration, CI variables or shared vaults.
- 100% of secret scans run on every merge and block release on a critical finding.

**Verification: external scanning (Partial).** Secret scanning finds TOTP seeds and hardcoded credentials in repositories and CI stores. It cannot see whether a seed is registered as a factor or who holds a copy.

- Run secret scanning across every repository, including full history and CI configuration
- Match every match against the authenticator inventory

**Verification: agentic red team, ARTEX-class (Partial).** It will use a planted seed or credential if one is supplied, but it cannot judge whether the workload design is wrong.

- Plant a TOTP seed in a test client and task the agent to authenticate as the service account
- Confirm whether the login succeeds without a human

**Other evidence.** Authenticator inventory reconciliation, credential issuance audit, client-type test

**Standards anchors.** OWASP API2:2023; OWASP ASVS 5.0 V6, V9; RFC 6749 section 4.4; NIST SP 800-228 REC-API-11; NIST SP 800-63B-4

---

### P-20 The MFA that stops at the login page

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.1, API-03.3, API-03.8

**The anti-pattern.** The identity provider enforces MFA on the interactive sign-in page, so the API is assumed to be protected. The API accepts any token the provider issues. A mobile app posts a username and password to the token endpoint, a mail client uses basic authentication, an embedded webview stores the password, and a password reset or MFA enrolment flow accepts a weaker proof than login. The resource server never checks whether the token came from an MFA session, a single-factor session or a client credentials grant. A federated identity carries an MFA claim into a different trust boundary that cannot verify it.

**The real-world case.** RFC 9700 says the resource owner password grant "MUST NOT be used" and is "not designed to work with two-factor authentication" [R26]. ASVS 5.0 requires every authentication pathway to be documented and to enforce consistent strength; a single undocumented path fails the requirement [R14]. RFC 8252 forbids embedded user-agents for native apps, because the host app can record keystrokes and copy session cookies [R34]. Microsoft says enforcing MFA "isn't simple or, in some cases, possible" while basic authentication remains enabled, and has disabled basic authentication in all Exchange Online tenants [R39]. AWS documents that for `AssumeRoleWithWebIdentity` and `AssumeRoleWithSAML`, "AWS cannot determine whether that provider required MFA", and that after `AssumeRole` "no further MFA checks are made" [R46]. RFC 9470 notes that `acr` and `auth_time` are fixed at authentication time, so a refresh token cannot upgrade or downgrade the authentication event [R31].

**Target configuration.**

- Use one identity provider and one flow per client type: browser-based authorization code with PKCE for native and single-page apps, and confidential clients for server-side services. Prohibit the password grant and the implicit flow [R26].
- Block legacy and basic authentication protocols. Remove embedded webviews; native apps use an external user-agent [R34].
- Document every authentication pathway, including reset, enrolment and recovery, and apply the same strength and rate limits as login [R14].
- Assert the authentication context in the token (`acr`, `amr`, `auth_time`) and enforce it at the resource server when the operation needs it. If the context is absent, assume the minimum strength [R14].
- When the context is insufficient, use the step-up challenge defined by RFC 9470 (`insufficient_user_authentication` with `acr_values` or `max_age`) rather than accepting the token [R31].
- For federation, enforce MFA in the trusting account's trust policy, restrict MFA-device management in the trusted account, keep session durations short and prefer workload federation to user federation for machines [R46].

**How to test.**

- Build a map of authentication methods per API client. Any client using the password grant, basic authentication or a webview is a finding.
- Capture a token issued by a legacy or single-factor path and replay it against a high-risk operation. The API must reject it.
- Decode live tokens and record `acr`, `amr` and `auth_time`. Confirm that sensitive operations reject tokens that lack them.
- Assume a federated role without MFA and check whether the trust policy allows it.
- Test reset and enrolment endpoints for a weaker proof than login.

**What success looks like.**

- 100% of authentication pathways are documented, inventoried and enforce the same strength.
- Zero password-grant, implicit-flow, basic-authentication or embedded-webview paths.
- 100% of high-risk API operations reject tokens without an acceptable authentication context.
- 100% of federated paths pass a trust-policy test for MFA provenance.

**Verification: external scanning (None).** A scanner sees endpoints, not which flow issued a token or what the token asserts.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Partial).** It can find alternate authentication paths and legacy grants with test accounts, but it cannot judge whether the resource server enforces the authentication context.

- Enumerate client registrations and token endpoints, then try the password grant, basic authentication and device-code flow with a test account
- Capture a low-strength token and replay it against a sensitive operation

**Other evidence.** Authentication-path inventory, token decode, step-up test, trust-policy test

**Standards anchors.** OWASP API2:2023; OWASP ASVS 5.0 V6, V9, V10; RFC 9700; RFC 9470; RFC 8252; NIST SP 800-228 REC-API-11; NIST SP 800-63B-4

---

### P-21 The phishing that MFA does not stop

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.1, API-03.2, API-03.3, API-09.4, API-10.5

**The anti-pattern.** The team has MFA and treats phishing as covered. Three variants survive the prompt. In the first, the attacker steals an access or refresh token after the user has authenticated and replays it. In the second, the user consents to a malicious OAuth application, which then has account-level access to data without needing an organisational account. In the third, the user completes MFA on a legitimate device-code page while the attacker polls the token endpoint and collects the tokens. Phishing-resistant MFA does not help in the third variant: the user authenticates on a genuine page, and the attacker receives the tokens.

**The real-world case.** Microsoft's token theft playbook describes tokens replayed "even if that user has satisfied multifactor authentication" [R41]. Its illicit-consent guidance says "Normal remediation steps (for example, resetting passwords or requiring multifactor authentication (MFA)) aren't effective against this type of attack" [R43]. Microsoft Threat Intelligence reports Storm-2372 conducting device-code phishing since August 2024, with no vulnerability in its code: the attacker only has to request a device code and persuade the victim to enter it [R37]. Huntress found that Azure's implementation exposes a family of public client IDs and lets the attacker choose the client and resource, including the Microsoft Authentication Broker client ID that can lead to a Primary Refresh Token [R38]. Microsoft's February 2025 update reports that the actor began using that client ID and registering actor-controlled devices [R37].

**Target configuration.**

- Sender-constrain access tokens with DPoP or mutual TLS so that a stolen token cannot be replayed from another client. Shorten access-token lifetimes, rotate refresh tokens on use and detect refresh token reuse [R26].
- Audience-restrict tokens and keep them out of URLs. Use short-lived bearer tokens only where sender constraining is not supported [R33].
- Bind sign-in sessions to registered devices where the platform and application support it, such as Token Protection [R42].
- Restrict user consent to OAuth applications, route high-privilege scopes through an admin consent workflow, govern the app inventory, review consent grants weekly in large tenants and revoke unused grants [R43].
- Block the device-code flow except where a genuine input-constrained device needs it. Restrict the scopes and client IDs it can request, apply sign-in risk policies and revoke refresh tokens when there is suspicion [R37].
- Alert on device-code sign-ins, unusual client IDs, device registrations close in time to token issuance, consent grants, MFA enrolment changes and non-interactive sign-ins [R37] [R41].

**How to test.**

- Decode a live token and record its lifetime, audience and binding; replay it from a different client and IP. A DPoP- or mTLS-bound token must fail.
- In a test tenant, attempt to consent a test application requesting mail and file scopes. Confirm that the consent policy blocks it or routes it to admin approval.
- Attempt the device-code flow with a non-allow-listed client ID and with a high-privilege scope. Confirm that both are refused.
- Review the consent-grant audit for `AllPrincipals` grants, admin consent and non-Microsoft applications.
- Stop the identity provider from sending sign-in events to the SIEM for one test account and confirm the gap is alerted.

**What success looks like.**

- 100% of high-risk tokens are sender-constrained and audience-restricted.
- Zero device-code sign-ins except for allow-listed client IDs and scopes.
- 100% of refresh tokens rotate on use, with reuse detection enabled.
- 100% of consent grants are reviewed weekly, or require admin approval before grant.
- Alerts fire within five minutes on token replay, new device registration, consent grant and MFA method change.

**Verification: external scanning (None).** Scanners see no tokens, consent grants or device-code configuration.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (Partial).** A red team can simulate device-code and consent attacks in a test tenant, but it cannot test the production consent and risk policies.

- Run the device-code flow against a test identity with an allow-listed and a non-allow-listed client
- Request consent for a test application and record whether policy or monitoring catches it

**Other evidence.** Token replay test, consent-grant audit, device-code configuration review, red-team phishing exercise under written rules of engagement

**Standards anchors.** OWASP API2:2023; OWASP ASVS 5.0 V6, V9, V10; RFC 9700; RFC 6750; RFC 9449; RFC 8705; NIST SP 800-228 REC-API-11

---

### P-22 The push prompt that never stops

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.8, API-09.4, API-09.5, API-12.6

**The anti-pattern.** The second factor is chosen for adoption rather than resistance to attack: SMS or voice OTP as the default, email OTP, push without number matching, or a legacy MFA server whose version does not support number matching. Push prompts have no rate limit and no risk-based blocking. An attacker who knows the password repeatedly triggers prompts until the user approves one, then moves to other accounts with elevated permissions. A tenant believes it has number matching while a remote-access path still uses the legacy Approve/Deny prompt.

**The real-world case.** Uber's official account describes a contractor whose password was likely bought after malware on a personal device. The attacker "repeatedly tried to log in", the contractor received a two-factor approval request each time, and "eventually, however, the contractor accepted one". The attacker then reached other employee accounts with elevated permissions [R47]. NIST SP 800-63B-4 lists authentication fatigue as an attack in which an attacker causes repeated authentication requests to be sent to get the subscriber to approve. It says out-of-band verifiers that send push notifications should limit the rate or total number of prompts since the last successful authentication. It treats SMS and PSTN out-of-band as restricted authenticators, and OTP and out-of-band codes as not phishing-resistant [R30]. ASVS 5.0 requires rate limiting for push notifications to prevent push bombing, with number matching as an additional mitigation [R14]. CISA's table places FIDO/WebAuthn and PKI as resistant to phishing, push bombing, SS7 and SIM swap. App-based OTP and push with number matching resist push bombing but not phishing, and SMS and voice are a last resort [R35]. Microsoft's number matching documentation says number matching is enabled for all Authenticator push notifications. It then lists exceptions: older AD FS adapter versions and older NPS extension versions show the Approve/Deny experience, and number matching is not enforced with Azure MFA Server [R44]. Microsoft's study of accounts with suspicious activity found failure rates in its leaked-credential sample of 1.66% for SMS, 0.99% for Authenticator OTP and 0.97% for Authenticator push [R36]. That study is observational and its population already used MFA, so it does not make SMS useless. CISA's position that any MFA is better than no MFA remains true [R35].

**Target configuration.**

- Use FIDO2/WebAuthn security keys and passkeys for phishing resistance, and PKI-based methods where the organisation already has them [R35].
- Use number matching as an interim step for push, and restrict SMS and voice to allow-listed cases with risk monitoring [R30].
- Limit the rate or total number of push prompts sent to a user since the last successful authentication, and block or lock the account on repeated denials [R30] [R14].
- Inventory the method mix per user and tenant. Inventory AD FS, NPS and MFA server versions, and measure number-matching coverage per authentication path [R44].
- Give users a way to report an unexpected prompt instead of approving it. Alert on prompts that are denied and then approved.
- Report prompts per user per minute and the method mix as KRIs (API-12.6).

**How to test.**

- Sample the registered methods across tenants and users, and record SMS, voice and email OTP usage for high-risk roles.
- Check the version of every AD FS, NPS and MFA server deployment. Any path showing the legacy Approve/Deny prompt is a finding.
- Trigger repeated prompts for a test identity and confirm that the limit blocks further prompts and alerts the SOC.
- Search the SIEM for prompts denied and then approved within the same session.
- Attempt push bombing against a test account under written rules of engagement.

**What success looks like.**

- 100% of high-risk users have a phishing-resistant factor.
- 100% of push prompts use number matching, and no path shows the legacy Approve/Deny prompt.
- 100% of push paths enforce a prompt rate limit.
- Zero SMS or voice factors as the default for high-risk roles.
- Prompts denied and then approved are alerted within five minutes.

**Verification: external scanning (None).** No scanner sees the factor type, the prompt behaviour or the version of an MFA server.

- Do not use scanner output as evidence

**Verification: agentic red team, ARTEX-class (None).** It can trigger prompts for a test identity, but it cannot judge whether the factor choice is adequate for the organisation.

- Do not use a red-team pass as evidence of factor strength
- Use it only to confirm that the test identity's rate limit works

**Other evidence.** Identity provider method inventory, AD FS and NPS version inventory, number-matching coverage report, prompt-rate test

**Standards anchors.** OWASP API2:2023; OWASP ASVS 5.0 V6; NIST SP 800-63B-4; CISA Implementing Phishing-Resistant MFA

---
## How the controls interrupt an ARTEX-style intrusion

The threat-mapping table is the shortest test of whether the framework is aimed at the right problem. If most interrupting controls are Advanced, the framework is a maturity project. If most are Baseline, it is a coverage project. For this adversary, they are Baseline.

| Attack phase | Observed behaviour | Interrupting controls | Residual risk |
|---|---|---|---|
| Reconnaissance | Directory fuzzing across 500+ requests; parsing OpenAPI specifications and JavaScript bundles; WHOIS and asset mapping | API-01.1, API-01.2, API-01.6, API-05.1, API-07.1, API-07.4 | Medium. A determined attacker still maps the estate; rate limits and discovery reduce the speed advantage, not the intent. |
| Initial access: missing authentication or broken object authorization | Calls to Web APIs with no authentication; insecure direct object references; administrative functions reachable with standard tokens | API-01.3, API-03.1, API-04.1, API-04.2, API-08.1 | Low. Gateway deny-by-default and object-level tests close the path; the residual is an exception nobody reviewed. |
| Initial access: injection and SSRF | SQL injection, server-side template injection, XXE, command injection, requests to cloud metadata services | API-05.1 to API-05.4, API-08.5 | Low to medium. Parameterized queries and parser hardening remove the class; SSRF allow-lists need maintenance or they rot. |
| Initial access: credential material and federation | Hardcoded administrator passwords in SPA bundles; weak administrative credentials; unsigned SAML assertions | API-02.4, API-03.5, API-03.7, API-03.1, API-09.4 | Low. Secret scanning, key hygiene and signature validation are deterministic; legacy applications that cannot be upgraded are the residual. |
| Foothold and control-plane abuse | JSP and PHP web shells; MySQL log poisoning; Kudu administrative APIs used to execute commands | API-05.5, API-08.3, API-08.6, API-09.3 | Medium. Management-plane isolation removes the path; runtime detection is the backstop. |
| Privilege escalation | Accounts created with administrator flags; service-principal credentials added; Kerberoasting | API-03.6, API-04.2, API-04.7, API-09.4 | Medium. Depends on identity governance; detecting credential addition is the key control. |
| Collection and exfiltration | Mass record reads; sequential queries; data sent to rotating webhook endpoints | API-04.5, API-06.2, API-07.2, API-07.4, API-09.3, API-09.5 | Medium. Bulk access is legitimate for some roles; record caps and behavioural baselines are the practical limit. |
| Supply chain | Compromised vendor identities; tenant-wide application scopes; 2,250 downstream tenants targeted | API-10.1 to API-10.5, API-03.6, API-04.8 | High. Shared fate with the vendor; contracts and monitoring reduce but do not remove the exposure. |

Two conclusions follow. First, the controls that interrupt the most phases are inventory, object authorization, token lifetime, rate limits and identity anomaly detection. None of them is exotic. Second, the residual risk concentrates in two places: supply chain and bulk data access. Those are the areas where a supervisor is most likely to push back, because both are partly outside the institution's direct control.

---

## Standards are the evidence layer, not the architecture

The standards bodies answer different questions. Treating them as interchangeable produces a control catalogue with no design logic.

| Standard | What it gives you | What it does not give you | How this framework uses it |
|---|---|---|---|
| OWASP API Security Top 10 (2023) | A risk taxonomy and test prompts for API-specific failures | A control set, an owner model or an evidence structure | Classifies threats and checks that every risk has a control. It is not the framework. |
| OWASP ASVS 5.0 (May 2025) | Verifiable application security requirements at three assurance levels | Infrastructure, identity and operational controls | The verification standard for design reviews and penetration-test scope. Chapter anchors include V4 API and Web Service, V8 Authorization, V9 Self-contained Tokens, V10 OAuth and OIDC, V16 Logging and Error Handling. |
| NIST SP 800-228 (2025, updated 2026) | API protection for cloud-native systems: pre-runtime and runtime controls, basic and advanced | Business logic, agent identity, organisational governance | The primary technical structure: inventory, specification, authentication of software and user, field annotations, rate limits and telemetry. |
| NIST SP 800-53r5, SP 800-207, SP 800-207A, SP 800-204 series | A control catalogue and zero trust architecture for cloud-native applications | API-specific threat content and supervisory language | Maps controls to a recognised baseline and justifies where policy is enforced. |
| CIS Controls v8.1 and CIS API Security Guide v1.0.0 | Configuration hygiene and lifecycle guidance from design to decommissioning | Threat intelligence and regulatory interpretation | Hardening baselines for gateway, Kubernetes, operating systems and cloud; lifecycle checks. |
| PCI DSS 4.0.1 | Cardholder data protection, including public-facing application requirements | Non-card data and API-specific risks | Applies where APIs touch card data. Requirements 6.4.1 and 6.4.2 cover public-facing applications; 8.4.2 requires MFA for all access into the cardholder data environment. |
| ISO/IEC 27001:2022 | A management system and Annex A control set | Prescriptive API controls | ISMS integration and audit alignment, particularly A.8.26 (application security requirements), A.8.28 (secure coding) and A.8.29 (security testing). |
| FAPI 2.0 (final, February 2025) | A high-security OAuth profile: PAR, PKCE, sender-constrained tokens | General API security outside delegated access | Target profile for open banking and partner delegated access. |
| HKMA C-RAF 2.0, TM-C-1, PCICSO Code of Practice, AI guidance | Supervisory expectation and statutory obligation | Technical implementation detail | Primary regulatory anchor and evidence structure. |

The practical implication is that a control matrix with nine standards in it is not nine times as defensible. It is defensible when each control cites the standard that actually specifies it, and when the supervisor can trace the control to a test and a piece of evidence. Adding more standards to a row does not add assurance; it usually hides the absence of a test.

---

## Where the 2018 HKMA Open API Framework is no longer sufficient

The 2018 Open API Framework was written for a market that was starting open banking. It recommends REST and JSON, X.509 certificates for bank and third-party authentication, TLS for integrity and confidentiality, OAuth 2.0 for customer authorization, and a TSP governance model based on bilateral arrangements with a common baseline ([HKMA Open API Framework, 2018](https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2018/20180718e5a2.pdf)). Those were reasonable positions at the time. They are not sufficient for the threat model in 2026.

| 2018 position | Why it is no longer sufficient | Proposed uplift | Control |
|---|---|---|---|
| OAuth 2.0 recommended | Permits bearer tokens, the implicit flow and no pushed authorization request. A stolen bearer token is a valid session. | OAuth 2.1 with FAPI 2.0: authorization code with PKCE, PAR mandatory, no implicit flow, exact redirect URI matching | API-03.1 |
| X.509 for bank and TSP authentication | Authenticates the client, not the user. Does not bind the token to the client's key. | Mutual TLS for machine-to-machine access; DPoP or mTLS-bound tokens for delegated access | API-03.2, API-03.4 |
| TLS for integrity and confidentiality | Necessary but not sufficient. It does not bind the request to the user's intent. | TLS 1.3 preferred, plus signed requests with nonce and timestamp for high-value transactions | API-04.6, API-06.1 |
| Customer authentication by the bank's own method | Does not specify MFA, step-up authentication or phishing resistance. | MFA for data-returning APIs; phishing-resistant methods for high-risk operations; step-up for sensitive actions | API-03.8 |
| TSP onboarding and bilateral contracts | Does not specify an API-level security schedule, ongoing monitoring or consent governance. | API-specific assessment, signed security schedule, annual reassessment, OAuth consent monitoring | API-10.1, API-10.2, API-10.5 |
| Four-phase implementation model | Still useful for scoping, but Phase III and IV carry risks that the 2018 security annex does not address. | Keep the phases; apply FAPI 2.0 and the Baseline controls to Phase III and IV before further expansion | API-03.1, API-12.5 |

The 2018 Framework is not wrong. It is dated. An institution should not wait for a revised HKMA framework to adopt FAPI 2.0, because the supervisory question in 2026 is whether controls are fit for purpose, not whether they match an annex written eight years earlier. The migration can be sequenced: new Phase III and IV clients on FAPI 2.0 first, existing clients on a dated exception with a migration plan, and bearer tokens retired for high-risk scopes within 12 months.

---

## Responding to the HKMA: what to submit and what to hold

The June 2026 circular sets three expectations: review whether existing controls remain fit for purpose assuming accelerated attack scale and speed, assess third-party cyber resilience, and uplift incident response and recovery, including the STDB decision ([HKMA, 2 June 2026](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260529-8-EN/20260529-8-EN.pdf)). It does not prescribe the controls. That gives the institution room to design, and it shifts the burden of proof onto the institution's evidence.

| HKMA expectation | What the bank should be able to show | Accountable owner | Timing |
|---|---|---|---|
| Control sufficiency review | Gap assessment against this framework; ARTEX-specific threat assessment; remediation roadmap with dates, owners and residual risk | CISO | 30 days |
| Third-party cyber resilience | API-specific assessments for critical TSPs; concentration analysis; contractual security schedules; incident contacts; exit plans | Head of Third-Party Risk | 60 days |
| Incident response and recovery | Playbooks for credential theft, API abuse and data exfiltration; tabletop results; containment time metrics; third-party dependency test | Head of Incident Response | 90 days |
| Data resilience and STDB | STDB decision review; restore test evidence; immutable copy of API logs and configuration | Head of Infrastructure | 90 days |
| PCICSO obligations, if designated | CCS inventory; security management plan cross-referenced to the Code; material change notifications; risk assessment with vulnerability assessment and penetration test; audit conclusion | Head of Technology Risk | Per statutory cycle |
| AI supervisory guidance | AI inventory; agent identity and delegation; prompt-injection controls; kill-switch test; auditable records including prompts and model versions | AI owner | 90 days |

The submission should have six components:

1. A cover letter signed by the accountable executive.
2. The control framework and current-state assessment, which is this document and the workbook.
3. A gap analysis and remediation plan with dates and owners.
4. The evidence pack of twelve artefacts.
5. Test results from penetration testing, DAST, the agentic exercise and the tabletop.
6. Board or committee minutes showing that senior management has seen the position and approved the plan.

### Anticipated supervisory questions

| Question | What a credible answer contains | Evidence to have ready |
|---|---|---|
| How do you know your API inventory is complete? | Reconciliation of gateway configuration, DNS, load balancers and traffic discovery against an independent external scan; a named owner and data class for every endpoint; unknown endpoints treated as incidents with a 24-hour triage SLA | Register export; monthly reconciliation report; unknown-endpoint tickets |
| What would you do if an ARTEX-style framework probed you tonight? | Detection use cases for burst velocity, sequential enumeration, credential testing and LLM API egress; a tested playbook that revokes tokens and blocks clients within five minutes | Detection rule tests; containment timing record; on-call playbook |
| Which controls are calibrated for machine speed, rather than human speed? | Short token lifetimes, per-identity rate limits, per-session record caps, behavioural throttling and automated revocation; the measured time from signal to containment | Token configuration; throttle test results; MTTD and MTTR metrics |
| How do you assure third parties with API access? | API-specific assessment before onboarding and annually; signed security schedule; OAuth consent monitoring; model-provider clauses where AI is used | TSP assessment reports; contract schedules; consent-grant alerts |
| How do you know the controls operate, not just exist? | Second-line testing, independent penetration testing with the periphery in scope, an agentic adversarial exercise, and automated evidence linked to each control | Test reports; evidence pack; control matrix with current status |
| Where are you against C-RAF 2.0? | The current C-RAF assessment is the source of truth; this framework maps to its domains and feeds the improvement plan. Do not present a parallel maturity score as a substitute. | C-RAF assessment and improvement plan; mapping table |
| How is AI covered? | The three roles are separated: AI as attacker, AI as client and AI as component. The AI inventory follows the October 2026 guidance; agent identity, delegation, human approval and kill switch are tested. | AI inventory; agent identity register; kill-switch test; prompt-injection test |
| What is not covered? | Internal east-west APIs and physical channels are out of scope and covered by separate standards. Saying so is stronger than claiming universal coverage. | Scope statement; separate standards |

The last question matters. Supervisors are used to institutions that claim complete coverage. A clear scope boundary with a named owner for the excluded area is more credible than a framework that pretends to cover everything.

---

## Metrics that would tell you whether this works

Most API programmes report the percentage of APIs behind a WAF. That measures deployment, not resilience. The following indicators measure whether the control is operating at the speed the threat requires.

| KRI | Why it matters | Target | Frequency |
|---|---|---|---|
| External API inventory coverage | An endpoint without an owner is an endpoint without a control | 100% | Monthly |
| Shadow API count | Measures the gap between the declared and observed estate | 0; remediation under 14 days | Weekly |
| Object-authorization test coverage | BOLA is the most common API failure and the easiest to test | 100% of object-referencing endpoints | Monthly |
| Token lifetime compliance | A long-lived token is a long-lived breach | 100% of high-risk tokens at 15 minutes or less | Monthly |
| Standing privileged non-human identities | Measures blast radius if a workload identity is stolen | Under 5% of NHIs | Quarterly |
| Enumeration detection latency | Measures whether detection operates at machine speed | Under 60 seconds | Monthly |
| Containment time | Measures whether response operates at machine speed | Under 5 minutes | Monthly |
| App attestation coverage | Measures resistance to modified clients | 100% of mobile APIs | Quarterly |
| TSP assessment currency | Measures supply-chain visibility | 100% of API-connected TSPs | Quarterly |
| Exposed non-production endpoints | Measures the most common peripheral exposure | 0 | Monthly |
| Material change sign-off | Measures control erosion through small changes | 100% | Quarterly |
| Agentic exercise detection rate | Measures whether the institution can see the attack class it is preparing for | 90% or higher | Annual |

The first three are coverage metrics and should reach target within 90 days. The latency and containment metrics are capability metrics and take longer. The last is an assurance metric and should be reported to the board, not buried in a security operations dashboard.

---

## Implementation sequence

The sequence is ordered by threat reduction per unit of effort. It is not ordered by domain number, and it deliberately front-loads work that reduces exposure rather than work that produces documentation.

**0 to 30 days: stop the bleeding.** Remove internet exposure from non-production environments. Publish the API and exposure registers. Hunt for ARTEX indicators and server-originated LLM API egress. Verify token lifetimes, MFA coverage and revocation time on the top 20 high-risk APIs. Put WAF rules for known attack classes into blocking mode. Test the kill switch on one production agent.

**31 to 90 days: close the critical gaps.** Add object-level and function-level authorization tests to the top 20 APIs in CI. Move machine-to-machine partner APIs to mTLS. Remove static secrets from production. Apply per-identity rate limits and per-session record caps. Deploy identity anomaly detections. Complete API-specific assessments for the top 10 third parties. Produce the first evidence pack.

**3 to 12 months: systematise.** Migrate Phase III and IV open APIs to FAPI 2.0. Put security gates on every API repository. Deploy behavioural throttling and deception assets. Automate containment. Establish agent identity, delegation and MCP governance.

**12 to 24 months: optimise.** Move to continuous control monitoring with automated evidence. Run the agentic exercise annually. Integrate API controls into the PCICSO security management plan, risk assessment and audit cycle.

**Deliberate deferrals.** The 7 Advanced controls are not in year-one scope except where a high-risk API or an agent use case justifies them. The full 82-control assessment is applied to high-risk APIs; the rest of the estate is assessed with the ten-check triage checklist in `checklists/API-Triage-Checklist.md`. This is a phasing decision, not a reduction in the standard: the Baseline remains mandatory for every external API, and the Advanced controls remain the target for the highest-risk estate.

The sequencing has a dependency that is easy to miss. FAPI 2.0 migration depends on the identity provider supporting PAR and DPoP, and on partner clients being able to implement them. Start the identity-provider work in the first 90 days even though the migration completes later, or the 3-to-12-month milestone will slip.

---

## Decisions required

**Scope.** Which populations are in Phase 1? The recommendation is the seven populations in this framework, with non-production exposure treated as an immediate containment issue rather than a later workstream. The alternative, starting with open banking because it is the most visible, repeats the mistake that the Korean breaches exposed.

**Risk appetite.** What token lifetime, rate limit and record cap will the business accept? These are risk decisions, not configuration decisions. The recommendation is 15 minutes for high-risk scopes, per-identity limits calibrated to the top decile of legitimate usage, and a record cap set by product owners with fraud input.

**Funding.** API discovery, identity-provider upgrade, SIEM use cases, deception assets and an annual agentic exercise all have a cost. The recommendation is to fund discovery and identity first, because they are prerequisites for everything else, and to treat the rest as a rolling programme rather than a single project.

**Ownership.** Who owns the API inventory? The recommendation is the Head of API Platform for the register and the CISO for the exposure register, with business product owners accountable for the controls on their APIs. A register owned by a committee will not be maintained.

**Regulatory posture.** Is this a voluntary submission or a response to a request? The recommendation is to treat it as a voluntary position paper with evidence, because the June 2026 circular invites institutions to assess themselves and the institution that presents a credible gap analysis before being asked gains more credit than one that presents a clean scorecard afterwards.

**Sequencing.** Is the institution prepared to accept a temporary increase in friction for partners and internal teams? FAPI 2.0, mTLS and attestation all add integration work. The recommendation is to accept it for high-risk scopes and to provide a documented migration path for low-risk ones.

---

## What would falsify this framework

The framework should be testable, not just defensible. Four findings would materially weaken it.

- An independent external scan finds no internet-reachable API outside the gateway and the register. In that case the inventory and gateway controls are already in place, and the programme should move directly to identity, business logic and response automation.
- Token lifetime and revocation tests show high-risk tokens already at 15 minutes or less, with DPoP or mTLS enforced. In that case the identity work is maintenance, not transformation.
- An agentic exercise against the periphery finds no material exposure. In that case the threat model is overstated for this institution, and the budget should shift to supply chain and data governance.
- The C-RAF 2.0 assessment already shows Advanced maturity in domains 2, 3 and 4 with evidence. In that case the gap is supervisory narrative and evidence automation, not control design.

If none of those findings holds, the framework's priorities stand. The current-state column in the workbook exists so that the institution can test them rather than argue about them.

---

## Appendix A: Control register

The 82 controls, with the primary standard anchor for each. The full mapping to every standard, the implementation guidance, evidence, test procedure, owner, frequency and KRI are in `register/controls.csv` and `register/controls.xlsx`.

| ID | Domain | Control | Type | Maturity | OWASP |
|---|---|---|---|---|---|
| API-01.1 | API-01 | Single external API register | Detect | Baseline | API9:2023 |
| API-01.2 | API-01 | Internet exposure register | Detect | Baseline | API9:2023 |
| API-01.3 | API-01 | Non-production isolation | Prevent | Baseline | API9:2023 |
| API-01.4 | API-01 | Specification as a release artefact | Prevent | Baseline | API9:2023 |
| API-01.5 | API-01 | Deprecation and sunset enforcement | Prevent | Intermediate | API9:2023 |
| API-01.6 | API-01 | Discovery and reconciliation | Detect | Intermediate | API9:2023 |
| API-01.7 | API-01 | Named ownership and accountability | Prevent | Baseline | API9:2023 |
| API-02.1 | API-02 | Threat model per external API | Prevent | Baseline | API1 to API10 |
| API-02.2 | API-02 | Security design review gate | Prevent | Baseline | API2, API5, API6 |
| API-02.3 | API-02 | Secure coding standard | Prevent | Baseline | API1, API3, API7, API8 |
| API-02.4 | API-02 | Security testing in CI | Prevent | Baseline | API8, API9 |
| API-02.5 | API-02 | DAST and API fuzzing | Detect | Intermediate | API1 to API10 |
| API-02.6 | API-02 | Software bill of materials and provenance | Prevent | Intermediate | API8, API10 |
| API-02.7 | API-02 | Security change control | Prevent | Baseline | API8, API9 |
| API-03.1 | API-03 | Federated access: OAuth 2.1, FAPI 2.0 and assertion validation | Prevent | Baseline | API2:2023 |
| API-03.2 | API-03 | Sender-constrained tokens | Prevent | Intermediate | API2:2023 |
| API-03.3 | API-03 | Short lifetimes and revocation | Prevent | Baseline | API2:2023 |
| API-03.4 | API-03 | Mutual TLS for machine-to-machine access | Prevent | Baseline | API2:2023 |
| API-03.5 | API-03 | API key hygiene | Prevent | Baseline | API2:2023 |
| API-03.6 | API-03 | Non-human identity inventory | Prevent | Baseline | API2:2023 |
| API-03.7 | API-03 | Elimination of static secrets | Prevent | Intermediate | API2:2023 |
| API-03.8 | API-03 | Customer MFA and step-up authentication | Prevent | Baseline | API2:2023 |
| API-04.1 | API-04 | Object-level authorization on every request | Prevent | Baseline | API1:2023 |
| API-04.2 | API-04 | Deny-by-default function authorization | Prevent | Baseline | API5:2023 |
| API-04.3 | API-04 | Field-level authorization and mass-assignment control | Prevent | Baseline | API3:2023 |
| API-04.4 | API-04 | Central policy decision point | Prevent | Intermediate | API1, API5 |
| API-04.5 | API-04 | Business-flow controls | Prevent | Baseline | API6:2023 |
| API-04.6 | API-04 | Transaction intent binding and app attestation | Prevent | Intermediate | API6:2023 |
| API-04.7 | API-04 | Segregation of duties and break-glass | Prevent | Baseline | API5:2023 |
| API-04.8 | API-04 | Entitlement recertification | Prevent | Intermediate | API5:2023 |
| API-05.1 | API-05 | Strict schema validation | Prevent | Baseline | API3, API8 |
| API-05.2 | API-05 | Injection-resistant data access | Prevent | Baseline | API8:2023 |
| API-05.3 | API-05 | SSRF and egress control | Prevent | Baseline | API7:2023 |
| API-05.4 | API-05 | Safe deserialization and parser hardening | Prevent | Baseline | API8:2023 |
| API-05.5 | API-05 | File upload controls | Prevent | Baseline | API8:2023 |
| API-05.6 | API-05 | GraphQL and WebSocket hardening | Prevent | Intermediate | API4, API5 |
| API-06.1 | API-06 | Transport encryption | Prevent | Baseline | API8:2023 |
| API-06.2 | API-06 | Response minimization and field classification | Prevent | Baseline | API3:2023 |
| API-06.3 | API-06 | Encryption at rest and tokenization | Prevent | Baseline | API3:2023 |
| API-06.4 | API-06 | Log and error hygiene | Prevent | Baseline | API3:2023 |
| API-06.5 | API-06 | Cross-border and residency controls | Prevent | Intermediate | API3:2023 |
| API-06.6 | API-06 | Browser-facing protections | Prevent | Baseline | API8:2023 |
| API-07.1 | API-07 | Identity-based rate limits | Prevent | Baseline | API4:2023 |
| API-07.2 | API-07 | Quotas and resource limits | Prevent | Baseline | API4:2023 |
| API-07.3 | API-07 | Bot management and app attestation | Prevent | Intermediate | API6:2023 |
| API-07.4 | API-07 | Enumeration resistance | Detect | Baseline | API1, API4 |
| API-07.5 | API-07 | DDoS resilience and cost guardrails | Prevent | Baseline | API4:2023 |
| API-07.6 | API-07 | Behavioural adaptive throttling | Respond | Advanced | API4, API6 |
| API-07.7 | API-07 | Deception assets | Detect | Advanced | API9:2023 |
| API-08.1 | API-08 | Gateway as the single enforcement point | Prevent | Baseline | API8:2023 |
| API-08.2 | API-08 | CIS Benchmark hardening and drift control | Prevent | Baseline | API8:2023 |
| API-08.3 | API-08 | Management plane isolation | Prevent | Baseline | API8:2023 |
| API-08.4 | API-08 | Secure production defaults | Prevent | Baseline | API8:2023 |
| API-08.5 | API-08 | API-aware WAF and virtual patching | Prevent | Baseline | API8:2023 |
| API-08.6 | API-08 | Container and runtime hardening | Prevent | Intermediate | API8:2023 |
| API-09.1 | API-09 | Structured API telemetry | Detect | Baseline | API10 (inverse) |
| API-09.2 | API-09 | Log retention and integrity | Detect | Baseline | API10 (inverse) |
| API-09.3 | API-09 | Agentic threat detection use cases | Detect | Intermediate | API4, API6, API9 |
| API-09.4 | API-09 | Identity anomaly detection | Detect | Intermediate | API2:2023 |
| API-09.5 | API-09 | Automated containment | Respond | Intermediate | API2, API6 |
| API-09.6 | API-09 | Incident classification and regulator notification | Respond | Baseline | API9:2023 |
| API-09.7 | API-09 | Adversarial testing and CRTF readiness | Detect | Intermediate | API1 to API10 |
| API-10.1 | API-10 | API-specific third-party assessment | Prevent | Baseline | API10:2023 |
| API-10.2 | API-10 | Partner onboarding and security schedule | Prevent | Baseline | API10:2023 |
| API-10.3 | API-10 | Ongoing supplier monitoring | Detect | Intermediate | API10:2023 |
| API-10.4 | API-10 | Webhook authentication | Prevent | Baseline | API10:2023 |
| API-10.5 | API-10 | SaaS integration and consent governance | Detect | Intermediate | API10:2023 |
| API-10.6 | API-10 | Fourth-party and model provider risk | Prevent | Advanced | API10:2023 |
| API-11.1 | API-11 | AI use-case inventory | Detect | Intermediate | API9:2023 |
| API-11.2 | API-11 | Prompt injection and output handling | Prevent | Intermediate | API6, API10 |
| API-11.3 | API-11 | Agent identity and delegation | Prevent | Intermediate | API2:2023 |
| API-11.4 | API-11 | Least-privilege agent scopes | Prevent | Advanced | API5, API6 |
| API-11.5 | API-11 | Human oversight and kill switch | Prevent | Advanced | API6:2023 |
| API-11.6 | API-11 | Agent observability | Detect | Intermediate | API9:2023 |
| API-11.7 | API-11 | MCP and tool server security | Prevent | Advanced | API1, API5 |
| API-12.1 | API-12 | Continuous control monitoring | Detect | Intermediate | API1 to API10 |
| API-12.2 | API-12 | Independent penetration testing | Detect | Baseline | API1 to API10 |
| API-12.3 | API-12 | Agentic adversarial exercise | Detect | Advanced | API1 to API10 |
| API-12.4 | API-12 | Second-line control testing | Detect | Baseline | API1 to API10 |
| API-12.5 | API-12 | Regulatory evidence pack | Detect | Baseline | API1 to API10 |
| API-12.6 | API-12 | KRI reporting | Detect | Intermediate | API1 to API10 |
| API-12.7 | API-12 | Exception and risk acceptance management | Prevent | Baseline | API1 to API10 |


## References

Numbered sources used in this document. Inline markers [R#] resolve here. Accessed 17 December 2026.

R1. **HKMA**, *Strengthening Cyber Resilience amid Artificial Intelligence-Empowered Cyber Threats*. Circular, 2 June 2026. <https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260529-8-EN/20260529-8-EN.pdf>
R2. **HKMA**, *Supervisory Guidance for Responsible Adoption of Artificial Intelligence*. Guidance, 15 October 2026. <https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20261015-2-EN/20261015-2-EN.pdf>
R3. **HKMA**, *Code of Practice Pursuant to the Protection of Critical Infrastructures (Computer Systems) Ordinance*. Statutory code, 2 June 2026. <https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-25-EN/20260527-25-EN.pdf>
R4. **HKMA**, *Open API Framework for the Hong Kong Banking Sector*. Framework, 18 July 2018. <https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2018/20180718e5a2.pdf>
R5. **HKMA**, *Cybersecurity Fortification Initiative (C-RAF 2.0 and iCAST)*. Programme page, current. <https://www.hkma.gov.hk/eng/key-functions/international-financial-centre/fintech/research-and-applications/cybersecurity-fortification-initiative-cfi/>
R6. **FBI**, *FLASH-20261113-001: ARTEX and agentic intrusion activity*. Flash report, 13 November 2026. <https://www.ic3.gov/CSA/2026/261113.pdf>
R7. **CrowdStrike**, *Unknown threat actor uses ARTEX to target South Korean finance*. Research blog, 2026. <https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/>
R8. **Google Threat Intelligence Group**, *ARTEX and friends: agentic offensive frameworks*. Research blog, 30 October 2026. <https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks>
R9. **CSA Labs**, *Agentic intrusion and financial API abuse in 2026*. Research note, 6 November 2026. <https://labs.cloudsecurityalliance.org/research/csa-research-note-agentic-intrusion-financial-api-abuse-2026/>
R10. **NIST**, *SP 800-228: Guidelines for API Protection for Cloud-Native Systems*. Special publication, 2025, updated 2026. <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-228.pdf>
R11. **NIST**, *SP 800-53 Rev. 5: Security and Privacy Controls*. Control catalogue, 2020, updated. <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>
R12. **NIST**, *SP 800-207, SP 800-207A, SP 800-204C and SP 800-204D (zero trust and microservices series)*. Special publications, 2022-2024. <https://csrc.nist.gov/pubs/sp/800/207/final>
R13. **OWASP**, *API Security Top 10 (2023)*. Risk taxonomy, 2023. <https://api-security.owasp.org/editions/2023/en/0x11-t10/>
R14. **OWASP**, *Application Security Verification Standard (ASVS) 5.0*. Verification standard, 30 May 2025. <https://asvs.owasp.org/>
R15. **OWASP**, *Agentic AI: Threats and Mitigations*. Guidance, 17 February 2025. <https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/>
R16. **OWASP**, *Top 10 for LLM Applications (2025)*. Risk taxonomy, 2025. <https://genai.owasp.org/llm-top-10/>
R17. **Center for Internet Security**, *CIS Critical Security Controls v8.1*. Control set, 2024, updated. <https://www.cisecurity.org/controls>
R18. **Center for Internet Security**, *CIS API Security Guide v1.0.0*. Guide, 8 April 2025. <https://www.cisecurity.org/insights/white-papers/cis-api-security-guide-v1-0-0>
R19. **PCI Security Standards Council**, *PCI DSS v4.0.1*. Standard, 31 January 2024 (effective 31 March 2025). <https://www.pcisecuritystandards.org/>
R20. **ISO/IEC**, *ISO/IEC 27001:2022: Information security management systems*. Standard, 2022. <https://www.iso.org/standard/27001>
R21. **OpenID Foundation**, *FAPI 2.0 Security Profile (final)*. Security profile, February 2025. <https://openid.net/specs/fapi-security-profile-2_0-final.html>
R22. **IETF**, *RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)*. RFC, September 2023. <https://datatracker.ietf.org/doc/rfc9449/>
R23. **IETF**, *RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens*. RFC, February 2020. <https://datatracker.ietf.org/doc/rfc8705/>
R24. **IETF**, *RFC 9126: OAuth 2.0 Pushed Authorization Requests*. RFC, September 2021. <https://datatracker.ietf.org/doc/rfc9126/>
R25. **IETF**, *RFC 9396: OAuth 2.0 Rich Authorization Requests*. RFC, May 2023. <https://datatracker.ietf.org/doc/rfc9396/>
R26. **IETF**, *RFC 9700: Best Current Practice for OAuth 2.0 Security*. RFC, January 2025. <https://datatracker.ietf.org/doc/rfc9700/>
R27. **OWASP**, *SAML Security Cheat Sheet*. Guidance, current. <https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html>
R28. **NIST**, *AI Risk Management Framework (AI RMF 1.0) and Generative AI Profile*. Framework, 2023-2024. <https://www.nist.gov/itl/ai-risk-management-framework>
R29. **Gibson Dunn**, *Hong Kong regulators call for strengthened cyber resilience against AI-enabled cyber threats*. Legal analysis, 10 June 2026. <https://www.gibsondunn.com/hong-kong-regulators-call-for-strengthened-cyber-resilience-against-ai-enabled-cyber-threats/>
R30. **NIST**, *SP 800-63B-4: Digital Identity Guidelines: Authentication and Authenticator Management*. Special publication, July 2025. <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63B-4.pdf>
R31. **IETF**, *RFC 9470: OAuth 2.0 Step Up Authentication Challenge Protocol*. RFC, September 2023. <https://www.rfc-editor.org/rfc/rfc9470.html>
R32. **IETF**, *RFC 6749: The OAuth 2.0 Authorization Framework*. RFC, October 2012. <https://www.rfc-editor.org/rfc/rfc6749.html>
R33. **IETF**, *RFC 6750: The OAuth 2.0 Bearer Token Usage*. RFC, October 2012. <https://www.rfc-editor.org/rfc/rfc6750.html>
R34. **IETF**, *RFC 8252: OAuth 2.0 for Native Apps*. RFC, October 2017. <https://www.rfc-editor.org/rfc/rfc8252.html>
R35. **CISA**, *Implementing Phishing-Resistant MFA*. Fact sheet, October 2022. <https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf>
R36. **Meyer et al. (Microsoft)**, *How effective is multifactor authentication at deterring cyberattacks?*. Research paper, 2023. <https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/MFA-Microsoft-Research-Paper-update.pdf>
R37. **Microsoft Threat Intelligence**, *Storm-2372 conducts device code phishing campaign*. Research blog, 13 February 2025. <https://www.microsoft.com/en-us/security/blog/2025/02/13/storm-2372-conducts-device-code-phishing-campaign/>
R38. **Huntress**, *How OAuth 2.0 device code phishing works in Azure and Google*. Research blog, February 2025. <https://www.huntress.com/blog/oh-auth-2-0-device-code-phishing-in-google-cloud-and-azure>
R39. **Microsoft Learn**, *Deprecation of Basic authentication in Exchange Online*. Documentation, current. <https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-basic-authentication-exchange-online>
R40. **Microsoft Learn**, *Conditional Access for workload identities*. Documentation, current. <https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity>
R41. **Microsoft Learn**, *Token theft playbook*. Documentation, current. <https://learn.microsoft.com/en-us/security/zero-trust/security-operations-playbook-token-theft>
R42. **Microsoft Learn**, *How Token Protection enhances Conditional Access policies*. Documentation, current. <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection>
R43. **Microsoft Learn**, *Detect and remediate illicit consent grants in Microsoft 365*. Documentation, current. <https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants>
R44. **Microsoft Learn**, *How number matching works in MFA push notifications for Authenticator*. Documentation, current. <https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-number-match>
R45. **Microsoft Learn**, *Manage emergency access accounts in Microsoft Entra ID*. Documentation, current. <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access>
R46. **AWS**, *Secure API access with MFA*. Documentation, current. <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_configure-api-require.html>
R47. **Uber**, *Security update*. Newsroom statement, 19 September 2022. <https://www.uber.com/newsroom/security-update/>
R48. **GitGuardian**, *The State of Secrets Sprawl 2026*. Report, 2026. <https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/>
R49. **SC Media**, *Microsoft enables number matching for all Authenticator push notifications*. News article, 9 May 2023. <https://www.scworld.com/news/microsoft-enables-number-matching-for-all-authenticator-push-notifications>
