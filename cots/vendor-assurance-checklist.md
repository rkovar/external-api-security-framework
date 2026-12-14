# Vendor and COTS assurance checklist

**Purpose:** for commercial software, the question is whether the deployment is configured and patched, not whether the code enforces the control. The institution cannot test a vendor's source, so the evidence comes from configuration, version, integration settings and attestation.

**Scope:** API gateways, ESBs, identity providers, SaaS integrations, backup, monitoring and AI model providers that hold API access or credentials.

## Checklist

| # | Area | Check | Evidence | Frequency |
|---|---|---|---|---|
| 1 | Version and patch | Supported version; critical CVEs patched within the vendor's stated SLA | Version inventory and CVE scan | Monthly |
| 2 | Hardening | CIS, STIG or vendor security guide applied; deviations recorded with a compensating control | Configuration audit report | Quarterly |
| 3 | Management plane | Not reachable from the internet; MFA enforced; no default accounts | External scan and configuration review | Quarterly |
| 4 | Default configuration | Sample applications, documentation, debug endpoints and default credentials removed | Configuration review | At onboarding and after every major upgrade |
| 5 | SSO and federation | SAML assertions signed and validated; OAuth scopes least privilege; redirect URIs exact | Configuration review and protocol test | Annually and after change |
| 6 | Keys and secrets | API keys scoped, hashed at rest, rotated; no shared administrative keys | Key inventory | Quarterly |
| 7 | Logging | Administrative and API audit logs forwarded to the SIEM; retention set | Log review | Quarterly |
| 8 | Attestation | Current SOC 2 Type II or ISO 27001; penetration test summary; scope covers the service actually used | Vendor assurance pack | Annually |
| 9 | SBOM and VEX | SBOM available; VEX statements for disputed CVEs | Vendor assurance pack | Annually and per major release |
| 10 | Disclosure and audit | Vulnerability disclosure SLA, breach notification timeline and right to audit in the contract | Contract | At signature and renewal |
| 11 | Concentration and exit | Fourth-party dependencies known; data portability and exit plan tested | Vendor assessment | Annually |

## Decision rules

- **No current attestation:** conditional approval only, with a named compensating control and an expiry date.
- **Critical CVE beyond the vendor SLA:** exception approved by the CISO, remediation within 30 days, or the service is isolated.
- **Management plane reachable from the internet:** fail. Remediate before go-live.
- **Unsigned SAML assertion or wildcard redirect URI:** fail. This is the configuration that the ARTEX reporting lists as an exploited weakness.

## What this checklist cannot do

It cannot test the vendor's code, confirm the vendor's internal controls beyond its attestation, or replace the vendor's own penetration test. It verifies the deployment and the assurance trail, which is the part the institution controls. Where the vendor offers an API that the institution consumes, the integration point is tested with the institution's own tools and accounts, not the vendor's assurances.
