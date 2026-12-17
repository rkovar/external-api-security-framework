# P-20 The MFA that stops at the login page

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.1, API-03.3, API-03.8

## The anti-pattern

The identity provider enforces MFA on the interactive sign-in page, so the API is assumed to be protected. The API accepts any token the provider issues. A mobile app posts a username and password to the token endpoint, a mail client uses basic authentication, an embedded webview stores the password, and a password reset or MFA enrolment flow accepts a weaker proof than login. The resource server never checks whether the token came from an MFA session, a single-factor session or a client credentials grant. A federated identity carries an MFA claim into a different trust boundary that cannot verify it.

## The real-world case

RFC 9700 says the resource owner password grant "MUST NOT be used" and is "not designed to work with two-factor authentication" [R26]. ASVS 5.0 requires every authentication pathway to be documented and to enforce consistent strength; a single undocumented path fails the requirement [R14]. RFC 8252 forbids embedded user-agents for native apps, because the host app can record keystrokes and copy session cookies [R34]. Microsoft says enforcing MFA "isn't simple or, in some cases, possible" while basic authentication remains enabled, and has disabled basic authentication in all Exchange Online tenants [R39]. AWS documents that for `AssumeRoleWithWebIdentity` and `AssumeRoleWithSAML`, "AWS cannot determine whether that provider required MFA", and that after `AssumeRole` "no further MFA checks are made" [R46]. RFC 9470 notes that `acr` and `auth_time` are fixed at authentication time, so a refresh token cannot upgrade or downgrade the authentication event [R31].

## Target configuration

- Use one identity provider and one flow per client type: browser-based authorization code with PKCE for native and single-page apps, and confidential clients for server-side services. Prohibit the password grant and the implicit flow [R26].
- Block legacy and basic authentication protocols. Remove embedded webviews; native apps use an external user-agent [R34].
- Document every authentication pathway, including reset, enrolment and recovery, and apply the same strength and rate limits as login [R14].
- Assert the authentication context in the token (`acr`, `amr`, `auth_time`) and enforce it at the resource server when the operation needs it. If the context is absent, assume the minimum strength [R14].
- When the context is insufficient, use the step-up challenge defined by RFC 9470 (`insufficient_user_authentication` with `acr_values` or `max_age`) rather than accepting the token [R31].
- For federation, enforce MFA in the trusting account's trust policy, restrict MFA-device management in the trusted account, keep session durations short and prefer workload federation to user federation for machines [R46].

## How to test

- Build a map of authentication methods per API client. Any client using the password grant, basic authentication or a webview is a finding.
- Capture a token issued by a legacy or single-factor path and replay it against a high-risk operation. The API must reject it.
- Decode live tokens and record `acr`, `amr` and `auth_time`. Confirm that sensitive operations reject tokens that lack them.
- Assume a federated role without MFA and check whether the trust policy allows it.
- Test reset and enrolment endpoints for a weaker proof than login.

## What success looks like

- 100% of authentication pathways are documented, inventoried and enforce the same strength.
- Zero password-grant, implicit-flow, basic-authentication or embedded-webview paths.
- 100% of high-risk API operations reject tokens without an acceptable authentication context.
- 100% of federated paths pass a trust-policy test for MFA provenance.

## Verification

**External scanning (None).** A scanner sees endpoints, not which flow issued a token or what the token asserts.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Partial).** It can find alternate authentication paths and legacy grants with test accounts, but it cannot judge whether the resource server enforces the authentication context.

- Enumerate client registrations and token endpoints, then try the password grant, basic authentication and device-code flow with a test account
- Capture a low-strength token and replay it against a sensitive operation

**Other evidence.** Authentication-path inventory, token decode, step-up test, trust-policy test

## Standards anchors

OWASP API2:2023; OWASP ASVS 5.0 V6, V9, V10; RFC 9700; RFC 9470; RFC 8252; NIST SP 800-228 REC-API-11; NIST SP 800-63B-4
