# Reference register

Numbered sources used in the framework and the pattern cards. Every inline marker [R#] resolves here. Accessed 14 December 2026. MFA-for-API sources added in v1.3 were accessed 17 December 2026. Paywalled standards are cited by document and clause; the URL is the publisher's page, not a full-text copy.

## Regulatory

**[R1]** HKMA, *Strengthening Cyber Resilience amid Artificial Intelligence-Empowered Cyber Threats*. Circular, 2 June 2026. <https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260529-8-EN/20260529-8-EN.pdf>  
Used for: Control sufficiency review, third-party resilience, incident response and STDB, CRTF, AI-driven threat task force.

**[R2]** HKMA, *Supervisory Guidance for Responsible Adoption of Artificial Intelligence*. Guidance, 15 October 2026. <https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20261015-2-EN/20261015-2-EN.pdf>  
Used for: ART principles, AI inventory, human oversight, kill switch, prompt injection, third-party AI risk, audit records.

**[R3]** HKMA, *Code of Practice Pursuant to the Protection of Critical Infrastructures (Computer Systems) Ordinance*. Statutory code, 2 June 2026. <https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-25-EN/20260527-25-EN.pdf>  
Used for: CCS designation, security management plan, asset management, supply chain, monitoring, risk assessment and audit.

**[R4]** HKMA, *Open API Framework for the Hong Kong Banking Sector*. Framework, 18 July 2018. <https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2018/20180718e5a2.pdf>  
Used for: 2018 baseline for OAuth 2.0, X.509, TLS, TSP governance; gap analysis.

**[R5]** HKMA, *Cybersecurity Fortification Initiative (C-RAF 2.0 and iCAST)*. Programme page, current. <https://www.hkma.gov.hk/eng/key-functions/international-financial-centre/fintech/research-and-applications/cybersecurity-fortification-initiative-cfi/>  
Used for: C-RAF 2.0 domains and maturity levels; iCAST.

## Threat intelligence

**[R6]** FBI, *FLASH-20261113-001: ARTEX and agentic intrusion activity*. Flash report, 13 November 2026. <https://www.ic3.gov/CSA/2026/261113.pdf>  
Used for: ARTEX tactics, exploitation of missing auth, IDOR, hardcoded credentials, unsigned SAML, Kudu abuse, LLM egress, recommended mitigations.

**[R7]** CrowdStrike, *Unknown threat actor uses ARTEX to target South Korean finance*. Research blog, 2026. <https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/>  
Used for: Korean intrusions, entry points, speed of access, web shells, exfiltration.

**[R8]** Google Threat Intelligence Group, *ARTEX and friends: agentic offensive frameworks*. Research blog, 30 October 2026. <https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks>  
Used for: ARTEX architecture, 1,600 exposed consoles, burst behaviour, defensive layers.

**[R9]** CSA Labs, *Agentic intrusion and financial API abuse in 2026*. Research note, 6 November 2026. <https://labs.cloudsecurityalliance.org/research/csa-research-note-agentic-intrusion-financial-api-abuse-2026/>  
Used for: Korean entry points, 67,000 individuals, business-logic controls, UAT pivot, deception.

## Standards

**[R10]** NIST, *SP 800-228: Guidelines for API Protection for Cloud-Native Systems*. Special publication, 2025, updated 2026. <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-228.pdf>  
Used for: REC-API-1 to REC-API-11, pre-runtime and runtime controls, two identities, limit types.

**[R11]** NIST, *SP 800-53 Rev. 5: Security and Privacy Controls*. Control catalogue, 2020, updated. <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>  
Used for: Control mapping for access control, audit, incident response, configuration management.

**[R12]** NIST, *SP 800-207, SP 800-207A, SP 800-204C and SP 800-204D (zero trust and microservices series)*. Special publications, 2022-2024. <https://csrc.nist.gov/pubs/sp/800/207/final>  
Used for: Zero trust architecture, policy enforcement, microservice security, software supply chain.

**[R13]** OWASP, *API Security Top 10 (2023)*. Risk taxonomy, 2023. <https://api-security.owasp.org/editions/2023/en/0x11-t10/>  
Used for: API1 to API10 risk classes used for threat classification and test prompts.

**[R14]** OWASP, *Application Security Verification Standard (ASVS) 5.0*. Verification standard, 30 May 2025. <https://asvs.owasp.org/>  
Used for: V4 API and Web Service, V8 Authorization, V9 Tokens, V10 OAuth and OIDC, V16 Logging.

**[R15]** OWASP, *Agentic AI: Threats and Mitigations*. Guidance, 17 February 2025. <https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/>  
Used for: Agent identity, goal hijacking, tool misuse, memory poisoning, human oversight.

**[R16]** OWASP, *Top 10 for LLM Applications (2025)*. Risk taxonomy, 2025. <https://genai.owasp.org/llm-top-10/>  
Used for: Prompt injection, insecure output handling, excessive agency, supply chain.

**[R17]** Center for Internet Security, *CIS Critical Security Controls v8.1*. Control set, 2024, updated. <https://www.cisecurity.org/controls>  
Used for: Inventory, configuration, access management, logging, incident response.

**[R18]** Center for Internet Security, *CIS API Security Guide v1.0.0*. Guide, 8 April 2025. <https://www.cisecurity.org/insights/white-papers/cis-api-security-guide-v1-0-0>  
Used for: API lifecycle from design to decommissioning.

**[R19]** PCI Security Standards Council, *PCI DSS v4.0.1*. Standard, 31 January 2024 (effective 31 March 2025). <https://www.pcisecuritystandards.org/>  
Used for: Requirements 6.4.1, 6.4.2 (public-facing applications) and 8.4.2 (MFA).

**[R20]** ISO/IEC, *ISO/IEC 27001:2022: Information security management systems*. Standard, 2022. <https://www.iso.org/standard/27001>  
Used for: ISMS integration; Annex A application security, secure coding and testing controls.

**[R21]** OpenID Foundation, *FAPI 2.0 Security Profile (final)*. Security profile, February 2025. <https://openid.net/specs/fapi-security-profile-2_0-final.html>  
Used for: PAR, PKCE, sender-constrained tokens for high-risk delegated access.

**[R22]** IETF, *RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)*. RFC, September 2023. <https://datatracker.ietf.org/doc/rfc9449/>  
Used for: Sender-constrained tokens.

**[R23]** IETF, *RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens*. RFC, February 2020. <https://datatracker.ietf.org/doc/rfc8705/>  
Used for: mTLS-bound tokens for machine-to-machine and partner access.

**[R24]** IETF, *RFC 9126: OAuth 2.0 Pushed Authorization Requests*. RFC, September 2021. <https://datatracker.ietf.org/doc/rfc9126/>  
Used for: PAR as required by FAPI 2.0.

**[R25]** IETF, *RFC 9396: OAuth 2.0 Rich Authorization Requests*. RFC, May 2023. <https://datatracker.ietf.org/doc/rfc9396/>  
Used for: Fine-grained agent and partner scopes.

**[R26]** IETF, *RFC 9700: Best Current Practice for OAuth 2.0 Security*. RFC, January 2025. <https://datatracker.ietf.org/doc/rfc9700/>  
Used for: Current OAuth security baseline; deprecation of implicit and password grants.

**[R27]** OWASP, *SAML Security Cheat Sheet*. Guidance, current. <https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html>  
Used for: Signature validation, audience restriction, replay protection for SAML assertions.

**[R28]** NIST, *AI Risk Management Framework (AI RMF 1.0) and Generative AI Profile*. Framework, 2023-2024. <https://www.nist.gov/itl/ai-risk-management-framework>  
Used for: AI governance, risk assessment and human oversight for agent use cases.

## Identity and authentication

### Primary and standards (Grade A)

**[R30]** NIST, *SP 800-63B-4: Digital Identity Guidelines: Authentication and Authenticator Management*. Special publication, July 2025. <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63B-4.pdf>  
Used for: AAL2 and AAL3 authenticator requirements, phishing resistance, restricted PSTN authenticators, push prompt rate limits, reauthentication timeouts.  
Evidence grade: A.

**[R31]** IETF, *RFC 9470: OAuth 2.0 Step Up Authentication Challenge Protocol*. RFC, September 2023. <https://www.rfc-editor.org/rfc/rfc9470.html>  
Used for: Step-up challenge with acr_values and max_age; acr and auth_time are fixed at authentication time.  
Evidence grade: A.

**[R32]** IETF, *RFC 6749: The OAuth 2.0 Authorization Framework*. RFC, October 2012. <https://www.rfc-editor.org/rfc/rfc6749.html>  
Used for: Client credentials grant for confidential clients; password grant and its deprecation in RFC 9700.  
Evidence grade: A.

**[R33]** IETF, *RFC 6750: The OAuth 2.0 Bearer Token Usage*. RFC, October 2012. <https://www.rfc-editor.org/rfc/rfc6750.html>  
Used for: Short-lived bearer tokens, no tokens in page URLs, audience restriction.  
Evidence grade: A.

**[R34]** IETF, *RFC 8252: OAuth 2.0 for Native Apps*. RFC, October 2017. <https://www.rfc-editor.org/rfc/rfc8252.html>  
Used for: External user-agent, no embedded webviews, PKCE for public native clients.  
Evidence grade: A.

**[R35]** CISA, *Implementing Phishing-Resistant MFA*. Fact sheet, October 2022. <https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf>  
Used for: Factor types ordered by the attacks they resist; push bombing, SS7 and SIM swap; SMS and voice as a last resort.  
Evidence grade: A.

### First-party evidence (Grade B)

**[R36]** Meyer et al. (Microsoft), *How effective is multifactor authentication at deterring cyberattacks?*. Research paper, 2023. <https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/MFA-Microsoft-Research-Paper-update.pdf>  
Used for: MFA risk reduction of 99.22% across the population and 98.56% for accounts with leaked credentials; failure rates of 1.66% for SMS, 0.99% for Authenticator OTP and 0.97% for Authenticator push. Observational; population already used MFA.  
Evidence grade: B.

**[R37]** Microsoft Threat Intelligence, *Storm-2372 conducts device code phishing campaign*. Research blog, 13 February 2025. <https://www.microsoft.com/en-us/security/blog/2025/02/13/storm-2372-conducts-device-code-phishing-campaign/>  
Used for: Device-code phishing active since August 2024; Microsoft Authentication Broker client ID can lead to a Primary Refresh Token; actor-controlled device registration.  
Evidence grade: B.

**[R38]** Huntress, *How OAuth 2.0 device code phishing works in Azure and Google*. Research blog, February 2025. <https://www.huntress.com/blog/oh-auth-2-0-device-code-phishing-in-google-cloud-and-azure>  
Used for: Provider differences in device-code flow: Google restricts scopes and requires app verification; Azure exposes a family of public client IDs.  
Evidence grade: B.

**[R39]** Microsoft Learn, *Deprecation of Basic authentication in Exchange Online*. Documentation, current. <https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-basic-authentication-exchange-online>  
Used for: Basic authentication disabled in all Exchange Online tenants; MFA enforcement is not simple or, in some cases, possible while basic authentication remains enabled.  
Evidence grade: B.

**[R40]** Microsoft Learn, *Conditional Access for workload identities*. Documentation, current. <https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity>  
Used for: Workload identities cannot perform MFA; block-only controls; coverage limits for managed identities and multitenant SaaS applications.  
Evidence grade: B.

**[R41]** Microsoft Learn, *Token theft playbook*. Documentation, current. <https://learn.microsoft.com/en-us/security/zero-trust/security-operations-playbook-token-theft>  
Used for: Tokens replayed even after the user has satisfied MFA; detection triggers for non-interactive sign-ins, MFA method addition and device registration.  
Evidence grade: B.

**[R42]** Microsoft Learn, *How Token Protection enhances Conditional Access policies*. Documentation, current. <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection>  
Used for: Device binding of sign-in sessions; platform and application availability limits.  
Evidence grade: B.

**[R43]** Microsoft Learn, *Detect and remediate illicit consent grants in Microsoft 365*. Documentation, current. <https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants>  
Used for: Illicit consent grants; password reset and MFA are not effective against the attack; consent-grant review and revocation.  
Evidence grade: B.

**[R44]** Microsoft Learn, *How number matching works in MFA push notifications for Authenticator*. Documentation, current. <https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-number-match>  
Used for: Number matching enabled for all Authenticator push notifications; exceptions for older AD FS adapters, older NPS extensions and Azure MFA Server.  
Evidence grade: B.

**[R45]** Microsoft Learn, *Manage emergency access accounts in Microsoft Entra ID*. Documentation, current. <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access>  
Used for: Exclusion of emergency accounts from Conditional Access; phishing-resistant method; monitoring; validation every 90 days.  
Evidence grade: B.

**[R46]** AWS, *Secure API access with MFA*. Documentation, current. <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_configure-api-require.html>  
Used for: MFA-protected API access only through AssumeRole or GetSessionToken; no long-term access keys, root credentials, U2F keys or federated users; web identity and SAML cannot be checked for MFA; no further MFA checks after AssumeRole; MFA-device management in a trusted account.  
Evidence grade: B.

**[R47]** Uber, *Security update*. Newsroom statement, 19 September 2022. <https://www.uber.com/newsroom/security-update/>  
Used for: MFA fatigue: a contractor accepted a two-factor approval request after repeated prompts; the attacker reached other employee accounts.  
Evidence grade: B.

**[R48]** GitGuardian, *The State of Secrets Sprawl 2026*. Report, 2026. <https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/>  
Used for: 28.65 million new hardcoded secrets in public GitHub commits in 2025; over 64% of secrets confirmed valid in 2022 still valid in January 2026; 59% of affected machines in the Shai-Hulud 2 dataset were CI/CD runners. Vendor-reported scan data; a lower bound for private environments.  
Evidence grade: B.

## Secondary

**[R29]** Gibson Dunn, *Hong Kong regulators call for strengthened cyber resilience against AI-enabled cyber threats*. Legal analysis, 10 June 2026. <https://www.gibsondunn.com/hong-kong-regulators-call-for-strengthened-cyber-resilience-against-ai-enabled-cyber-threats/>  
Used for: Interpretation that the June circular builds on existing requirements rather than prescribing new controls.

**[R49]** SC Media, *Microsoft enables number matching for all Authenticator push notifications*. News article, 9 May 2023. <https://www.scworld.com/news/microsoft-enables-number-matching-for-all-authenticator-push-notifications>  
Used for: Publication date of the number matching default. Chronology only; not used as the sole basis for a control.  
Evidence grade: C.

