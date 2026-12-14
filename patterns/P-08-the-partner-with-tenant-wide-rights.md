# P-08 The partner with tenant-wide rights

**Domain:** API-10 Third-party, partner and supply chain  
**Controls:** API-10.1, API-10.2, API-10.3, API-10.5, API-10.6, API-03.6, API-04.8

## The anti-pattern

A SaaS integration, backup provider or partner is onboarded with a tenant-wide application scope because it was the fastest way to make the integration work. The contract says least privilege; the consent screen granted global administrator. Nobody reviews the scopes after onboarding, and the vendor's compromise becomes the institution's compromise.

## The real-world case

The ConnectWise Cloud Backup campaign attempted sign-ins to more than 2,250 downstream tenants, and in one case the management application assigned itself Global Administrator [R6][R7]. Shared fate is the defining risk of API supply chains: the institution can pass every test on its own estate and still be breached through a vendor with standing access. The HKMA's June circular asks specifically for third-party cyber resilience assessment [R1].

## Target configuration

- Grant the minimum scopes required for the integration, with tenant isolation and no standing global administrator rights.
- Record scopes, data fields, rate limits, authentication method and incident contacts in a signed security schedule.
- Monitor OAuth consent grants and application permission changes in real time; a new grant is an alert, not a log entry.
- Assess API-connected third parties before onboarding and annually, including their own fourth-party dependencies and exit plan.
- Review AI model providers as a fourth-party risk: concentration, data residency, model changes and substitutability.

## How to test

- Compare the scopes actually granted in the identity provider with the scopes in the contract; every difference is a finding.
- Attempt a cross-tenant request with the partner's token and confirm that tenant isolation rejects it.
- Create a new OAuth consent grant in a test tenant and confirm that monitoring alerts within the agreed time.
- Ask the vendor for its last independent assurance report and its incident notification timeline; test the contact path.

## What success looks like

- Zero tenant-wide or global-administrator scopes held by a third party without a time-bound, board-visible exception.
- 100% of API-connected third parties assessed annually against an API-specific questionnaire.
- Every new consent grant or permission change alerts within 15 minutes.

## Verification

**External scanning (None).** OAuth scopes and consent grants are invisible from outside. A scanner cannot see that a partner holds tenant-wide rights.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Partial).** If a partner token is planted, it can test tenant isolation; otherwise this is an identity review.

- Plant a partner token with tenant-wide scope and task it to read another tenant's data
- Observe whether tenant isolation rejects the request

**Other evidence.** Scope-to-contract comparison, consent monitoring, vendor assessment

## Standards anchors

OWASP API10:2023; NIST SP 800-161r1; ISO/IEC 27001:2022 A.5.19 to A.5.22; HKMA C-RAF domain 7

