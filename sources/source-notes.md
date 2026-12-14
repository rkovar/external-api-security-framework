# Source notes

Working notes on the key sources: what each says, what was verified and which parts of the framework depend on it. These are the notes behind the reference register, not a substitute for it. Where a fact was taken from a secondary source, that is stated.

# Research notes (sources and verified facts)

## HKMA
- Circular 2 June 2026, "Strengthening Cyber Resilience amid Artificial Intelligence-Empowered Cyber Threats", ref B1/15C G4/58C. Asks AIs to critically review sufficiency of controls assuming accelerated scale/speed; assess third-party cyber resilience; uplift IR/recovery incl. scenario testing; review STDB. References SPM TM-C-1 and C-RAF 2.0. Announces AI-driven cyber risk task force; Cyber Resilience Testing Framework (CRTF) with initial test run targeted late 2026; MoU with Commissioner of Critical Infrastructure; Sectoral Code of Practice under PCICSO in operation 2 June 2026.
  https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260529-8-EN/20260529-8-EN.pdf
- AI supervisory guidance 15 Oct 2026, supersedes 2019 High-level Principles. "ART" principles: Accountability, Resilience, Trust. AI inventory (purpose, owner, provider, model, risk class, lifecycle, approval, dependencies, controls); owner per use case; human oversight; materiality/risk assessment; testing incl. adversarial for high-risk; kill switch for material/high-risk; auditable records incl. prompts and model versions; third-party AI risk incl. concentration, continuity, substitutability, exit; cyber risks incl. data poisoning, prompt injection, safeguard bypass; "should not rely solely on model instructions or filters".
  https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20261015-2-EN/20261015-2-EN.pdf
- PCICSO Code of Practice for AIs designated as CI operators, issued 2 June 2026. CCS designation criteria (material role, sensitive data, interconnection, resilience systems). Security management plan board-endorsed, reviewed at least every 2 years. Sections 6.2.5-6.2.27, 6.3 (risk assessment incl. vulnerability assessment and pen test), 6.4 (audit). 6.2.8 security by design; 6.2.9 asset management; 6.2.25 supply chain (Dec 2023 TPSP circular); 6.2.26 monitoring and detection incl. mobile code/scripts.
  https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-25-EN/20260527-25-EN.pdf
- C-RAF (Dec 2016): 7 domains - Governance; Identification; Protection (infrastructure, access control, data security, secure coding, patch, remediation); Detection (vuln detection, anomaly detection, incident detection, threat monitoring); Response and recovery; Situational awareness; Third-party risk management. Maturity baseline/intermediate/advanced; iCAST.
- Open API Framework 2018: four phases (product info; subscription; account info; transactions). Protections escalate. Annex B: REST/JSON, X.509, TLS, OAuth 2.0, customer auth by bank's own method, TSP governance bilateral with common baseline.
  https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2018/20180718e5a2.pdf

## ARTEX / agentic threat
- ARTEX: open-source Go multi-agent pentest framework, released July 2026 by "Autumn-27"; removed 8 Oct 2026; six specialised sub-agents; uses frontier and Chinese models; forks incl. ScopeWeaver, ARTEX PRO; >1,600 exposed consoles by early Nov 2026 (Censys ~815 distinct deployments); campaigns since late Aug 2026 across finance, government, tech, defence, semiconductor, energy, healthcare, manufacturing, telecom, legal.
- South Korea: late Sep-early Oct 2026; broker-facing loan progress inquiry service and employee mobile work-support system; ~67,000 individuals' personal data exfiltrated; actor likely Chinese-speaking, financially motivated.
- ConnectWise Cloud Backup supply chain compromise; attempted sign-ins to >2,250 downstream tenants; management app assigned itself Global Administrator in one case.
- Speed: bursts 2-25 seconds; 27 events in 23 seconds; 500+ web requests directory fuzzing; one case first account to deep access ~15 minutes; some <3 hours to privileged cloud access.
- Exploits: missing auth on Web APIs, IDOR, SQLi, SSTI, XXE, SSRF, unsigned SAML assertions, anonymous file upload, hardcoded admin passwords in SPA JS bundles, weak admin credentials, command injection, auth bypass. Web shells (JSP/PHP), MySQL log poisoning, Kudu/SCM API abuse.
- Defensive layers (Mandiant/GTIG): protect control planes; short-lived workload credentials; harden configs; application protections; behavioural volumetric detection.
- FBI recommendations: inventory all internet-facing apps incl. peripheral; restrict admin/publishing interfaces; zero trust access; least privilege on multi-tenant app permissions; monitor credential additions/role changes; hunt LLM API egress; rate limit violations; preserve evidence.
- CSA Labs: business-logic controls (server-side transaction validation, signed API requests, app attestation, new-beneficiary cooling periods, maker-checker); IP allow-list bypass via fetcher pools; UAT/staging pivot; deception/canary credentials; behavioural detection.
  https://www.ic3.gov/CSA/2026/261113.pdf
  https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/
  https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks
  https://labs.cloudsecurityalliance.org/research/csa-research-note-agentic-intrusion-financial-api-abuse-2026/

## Standards
- NIST SP 800-228 (final 27 June 2025; updated March 2026): pre-runtime and runtime; basic and advanced. Risks: lack of visibility/inventory; missing/incorrect authorization; broken authentication; unrestricted resource consumption; sensitive information leakage; insufficient input validation. REC-API-1 spec; REC-API-2 IDL; REC-API-3 schema/validation; REC-API-4 centralized governance/inventory/discovery/versioning; REC-API-5 request/response validation; REC-API-6 public/internal field annotation; REC-API-6.1 permissions; REC-API-7 semantic type/PII; REC-API-8 runtime inventory; REC-API-9 encryption; REC-API-10 general request validation/WAF/bot/DoS; REC-API-11 authentication incl. MFA, credential stuffing, two identities (software + user), cryptographic verification, standard mechanisms. Appendix C limit types. Distributed gateway pattern aligns with zero trust.
- OWASP API Top 10 2023: API1 BOLA; API2 Broken Authentication; API3 Broken Object Property Level Authorization; API4 Unrestricted Resource Consumption; API5 BFLA; API6 Unrestricted Access to Sensitive Business Flows; API7 SSRF; API8 Security Misconfiguration; API9 Improper Inventory Management; API10 Unsafe Consumption of APIs.
- OWASP ASVS 5.0.0 published 30 May 2025; 17 chapters; V4 API and Web Service; V8 Authorization; V9 Self-contained Tokens; V10 OAuth and OIDC; V16 Logging and Error Handling.
- OWASP Agentic AI - Threats and Mitigations, 17 Feb 2025.
- CIS Controls v8.1 (June 2024; v8.1.1 Aug 2024; v8.1.2 Mar 2025). CIS API Security Guide v1.0.0, 8 April 2025, lifecycle design-development-deployment-operation-decommissioning.
- FAPI 2.0 Security Profile final 19/22 Feb 2025. PAR and PKCE mandatory; sender-constrained tokens mandatory via mTLS or DPoP.
- OAuth 2.1 still an IETF draft as of late 2026 (rev -17/-18), not an RFC.
- PCI DSS 4.0.1 published 31 Jan 2024, effective 31 Mar 2025; 6.4.1/6.4.2 public-facing apps; 8.4.2 MFA all CDE access.
- NIST SP 800-204D (Feb 2024); SP 800-204C (Mar 2022); SP 800-207A (Sep 2023).
- Gibson Dunn summary of SFC/HKMA 2 June 2026 circulars: HKMA circular does not specify particular controls, builds on existing requirements, emphasises fit-for-purpose review and testing.
  https://www.gibsondunn.com/hong-kong-regulators-call-for-strengthened-cyber-resilience-against-ai-enabled-cyber-threats/
