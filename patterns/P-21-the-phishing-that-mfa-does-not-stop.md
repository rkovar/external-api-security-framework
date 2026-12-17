# P-21 The phishing that MFA does not stop

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.1, API-03.2, API-03.3, API-09.4, API-10.5

## The anti-pattern

The team has MFA and treats phishing as covered. Three variants survive the prompt. In the first, the attacker steals an access or refresh token after the user has authenticated and replays it. In the second, the user consents to a malicious OAuth application, which then has account-level access to data without needing an organisational account. In the third, the user completes MFA on a legitimate device-code page while the attacker polls the token endpoint and collects the tokens. Phishing-resistant MFA does not help in the third variant: the user authenticates on a genuine page, and the attacker receives the tokens.

## The real-world case

Microsoft's token theft playbook describes tokens replayed "even if that user has satisfied multifactor authentication" [R41]. Its illicit-consent guidance says "Normal remediation steps (for example, resetting passwords or requiring multifactor authentication (MFA)) aren't effective against this type of attack" [R43]. Microsoft Threat Intelligence reports Storm-2372 conducting device-code phishing since August 2024, with no vulnerability in its code: the attacker only has to request a device code and persuade the victim to enter it [R37]. Huntress found that Azure's implementation exposes a family of public client IDs and lets the attacker choose the client and resource, including the Microsoft Authentication Broker client ID that can lead to a Primary Refresh Token [R38]. Microsoft's February 2025 update reports that the actor began using that client ID and registering actor-controlled devices [R37].

## Target configuration

- Sender-constrain access tokens with DPoP or mutual TLS so that a stolen token cannot be replayed from another client. Shorten access-token lifetimes, rotate refresh tokens on use and detect refresh token reuse [R26].
- Audience-restrict tokens and keep them out of URLs. Use short-lived bearer tokens only where sender constraining is not supported [R33].
- Bind sign-in sessions to registered devices where the platform and application support it, such as Token Protection [R42].
- Restrict user consent to OAuth applications, route high-privilege scopes through an admin consent workflow, govern the app inventory, review consent grants weekly in large tenants and revoke unused grants [R43].
- Block the device-code flow except where a genuine input-constrained device needs it. Restrict the scopes and client IDs it can request, apply sign-in risk policies and revoke refresh tokens when there is suspicion [R37].
- Alert on device-code sign-ins, unusual client IDs, device registrations close in time to token issuance, consent grants, MFA enrolment changes and non-interactive sign-ins [R37] [R41].

## How to test

- Decode a live token and record its lifetime, audience and binding; replay it from a different client and IP. A DPoP- or mTLS-bound token must fail.
- In a test tenant, attempt to consent a test application requesting mail and file scopes. Confirm that the consent policy blocks it or routes it to admin approval.
- Attempt the device-code flow with a non-allow-listed client ID and with a high-privilege scope. Confirm that both are refused.
- Review the consent-grant audit for `AllPrincipals` grants, admin consent and non-Microsoft applications.
- Stop the identity provider from sending sign-in events to the SIEM for one test account and confirm the gap is alerted.

## What success looks like

- 100% of high-risk tokens are sender-constrained and audience-restricted.
- Zero device-code sign-ins except for allow-listed client IDs and scopes.
- 100% of refresh tokens rotate on use, with reuse detection enabled.
- 100% of consent grants are reviewed weekly, or require admin approval before grant.
- Alerts fire within five minutes on token replay, new device registration, consent grant and MFA method change.

## Verification

**External scanning (None).** Scanners see no tokens, consent grants or device-code configuration.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Partial).** A red team can simulate device-code and consent attacks in a test tenant, but it cannot test the production consent and risk policies.

- Run the device-code flow against a test identity with an allow-listed and a non-allow-listed client
- Request consent for a test application and record whether policy or monitoring catches it

**Other evidence.** Token replay test, consent-grant audit, device-code configuration review, red-team phishing exercise under written rules of engagement

## Standards anchors

OWASP API2:2023; OWASP ASVS 5.0 V6, V9, V10; RFC 9700; RFC 6750; RFC 9449; RFC 8705; NIST SP 800-228 REC-API-11
