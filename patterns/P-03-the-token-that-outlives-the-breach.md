# P-03 The token that outlives the breach

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.1, API-03.2, API-03.3, API-03.4, API-03.8

## The anti-pattern

A bearer token issued at login remains valid for eight hours, is accepted by every resource server, and cannot be revoked before expiry. When an attacker steals it, the institution's only options are to wait or to break the user's session. A stolen token is a valid session for as long as it lives.

## The real-world case

ARTEX was often handed compromised credentials and told to continue [R6]. In one Korean intrusion the actor moved from a first compromised account to deep system access in about 15 minutes [R7]. Long-lived bearer tokens and unsigned federation assertions turn a single credential theft into a durable foothold; the FBI explicitly lists unsigned SAML assertions among the exploited weaknesses [R6]. Token lifetime is therefore a containment control, not a convenience setting.

## Target configuration

- Use OAuth 2.1 with the FAPI 2.0 Security Profile for delegated access: authorization code with PKCE, pushed authorization requests, exact redirect URI matching, no implicit flow and no password grant.
- Sender-constrain high-risk tokens with DPoP or mutual TLS so that a stolen token cannot be replayed from another client.
- Set access-token lifetime to 15 minutes or less for high-risk scopes and 60 minutes for low-risk scopes; rotate refresh tokens on use.
- Propagate revocation to every resource server within five minutes, and test the propagation path rather than the revocation button.
- Validate SAML assertions and OIDC ID tokens fully: signature, issuer, audience, recipient, expiry and replay cache; reject unsigned assertions.

## How to test

- Decode a live token and record its lifetime, audience and binding; compare against the standard for its scope.
- Revoke a session and replay the token against every resource server, measuring the time until the last server rejects it.
- Steal a token in a test harness and replay it from a different client and IP; a DPoP or mTLS-bound token must fail.
- Send an unsigned SAML assertion and a replayed assertion to the federation endpoint; both must be rejected and alerted.

## What success looks like

- 100% of high-risk tokens have a lifetime of 15 minutes or less and are sender-constrained.
- Revocation takes effect on all resource servers within five minutes, evidenced by a timestamped test.
- Zero bearer tokens accepted for fund movement, data export or administrative operations.

## Verification

**External scanning (None).** No external scanner decodes a token, checks its binding or measures revocation propagation. A clean scan is not evidence for this control.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Partial).** It will use a stolen token if one is planted, but measuring lifetime and revocation is a protocol test, not an exploit.

- Plant a token in a test client and task the agent to reuse it after revocation
- Observe whether the replay succeeds and how long the window stays open

**Other evidence.** Token decode, revoke-and-replay test, DPoP or mTLS binding test

## Standards anchors

OWASP API2:2023; OWASP ASVS 5.0 V9, V10; FAPI 2.0; RFC 9449; RFC 8705; NIST SP 800-228 REC-API-11

