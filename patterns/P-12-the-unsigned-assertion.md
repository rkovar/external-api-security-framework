# P-12 The unsigned assertion

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.1, API-03.3

## The anti-pattern

The federation endpoint accepts a SAML assertion because the signature check is optional, misconfigured or disabled for a legacy partner. An attacker with a test account can forge an assertion for any user, including an administrator, and the service will trust it.

## The real-world case

The FBI lists unsigned SAML assertions among the weaknesses ARTEX exploited [R6]. Federation is a trust boundary: if the assertion is not signed and validated, the service is trusting whoever can reach the endpoint. The fix is deterministic and cheap, which makes its absence a governance failure as much as a technical one.

## Target configuration

- Require signatures on SAML assertions and responses; reject unsigned assertions rather than treating the signature as optional.
- Validate issuer, audience, recipient, subject confirmation and expiry; reject assertions outside the allowed clock skew.
- Maintain a replay cache keyed on assertion ID for at least the assertion lifetime.
- Harden the XML parser: disable DTDs and external entities, cap document size and depth.
- Rotate signing certificates on a schedule and pin the trust anchor; alert on unknown signing keys.

## How to test

- Send an unsigned assertion with a valid subject; the endpoint must reject it and raise an alert.
- Modify a signed assertion after signing; the signature must fail.
- Replay a valid assertion within its lifetime; the replay cache must reject the second use.
- Present an assertion with the wrong audience or recipient; validation must fail.

## What success looks like

- 100% of federation endpoints reject unsigned, modified, expired and replayed assertions.
- Every rejection is logged with the reason and the issuer.
- No legacy partner exception permits unsigned assertions.

## Verification

**External scanning (None).** Scanners do not forge SAML assertions. Federation validation is a protocol test.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Partial).** Reported ARTEX activity exploited unsigned assertions. A red team can test federation with a test account and the identity provider metadata.

- Send an unsigned assertion and a replayed assertion
- Check whether the service logs and alerts on rejection
- Attempt audience and recipient manipulation

**Other evidence.** Protocol test suite for SAML and OIDC validation

## Standards anchors

OWASP SAML Security Cheat Sheet; OWASP ASVS 5.0 V10; NIST SP 800-228 REC-API-11

