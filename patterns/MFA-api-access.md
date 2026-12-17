# MFA for API access: crosswalk

**Status:** added in v1.3, 17 December 2026. **Register:** no new controls. The MFA findings map to existing controls API-02.4, API-03.1 to API-03.8, API-09.4, API-09.5, API-10.5 and API-12.6.

MFA for API access works only at the point where a human obtains a token. It does not authenticate software callers, protect tokens after they are issued, or close authentication paths that bypass the prompt. The cards below treat the phrase as shorthand for five different proposals and test them separately.

## Five claims, judged separately

| ID | Claim | Status | Deciding evidence |
|---|---|---|---|
| C1 | Require MFA at the identity provider when a human obtains a token that an API client will use. | Supported | [R30] [R36] |
| C2 | Require MFA from the API client or workload itself. | Not supported | [R40] [R46] |
| C3 | Require MFA to use the API's administrative console or developer portal. | Supported, as a case of C1 | [R35] [R45] |
| C4 | Require a stronger or more recent authentication for sensitive API operations. | Supported when the resource server and authorization server both implement it | [R31] [R14] |
| C5 | Use MFA to stop stolen API keys or tokens from working. | False as stated | [R41] [R26] [R37] |

The supported cases are narrower than the common phrase suggests. C4 is a protocol between a resource server and an authorization server, not a property of a token. C5 fails because an MFA prompt at login cannot stop a token that was issued after the prompt and then stolen.

## The 14 anti-patterns and where they live

| # | Anti-pattern | Card | Failure mode |
|---|---|---|---|
| 1 | MFA for machines | P-19 | Factor becomes a shared secret; there is no human to answer |
| 2 | Shared "team" TOTP | P-19 | Second factor is a bearer secret that any holder can use |
| 3 | Second static secret called MFA | P-19 | Two secrets, one holder, no independence |
| 4 | MFA on the main login only | P-20 | Password grant, basic authentication, embedded webviews and reset or enrolment paths bypass the prompt |
| 5 | Relying party ignores the authentication context | P-20 | The API accepts tokens without checking `acr`, `amr` or `auth_time` |
| 6 | MFA claim not portable across a trust boundary | P-20 | A federated sign-in carries no MFA provenance the trusting party can verify |
| 7 | Exclusions without compensating controls | P-15 | An un-MFA'd path remains after its reason has gone |
| 8 | Replayable long-lived tokens | P-03 | MFA is a one-time gate; the token survives it |
| 9 | MFA against consent phishing | P-21 | An external OAuth app gets account-level access without an organisational account |
| 10 | MFA against device-code phishing | P-21 | The user completes MFA on a legitimate page; the attacker receives the tokens |
| 11 | Weak factors and silent downgrades | P-22 | SMS, voice, legacy Approve/Deny prompts |
| 12 | Unbounded push prompts | P-22 | Push bombing until the user approves |
| 13 | MFA as a substitute for authorization | P-02 | Broad tokens, missing audience checks, object-level failures |
| 14 | Login-only monitoring | P-14 | Tokens, refresh events, workloads and MFA changes are unseen |

## Wrong pattern, right pattern

| Wrong pattern | Right pattern |
|---|---|
| TOTP on a service account | Workload federation, mTLS, short-lived credentials [R40] [R46] |
| Shared TOTP for a team | Per-person factors; remove the shared secret [R30] |
| API key plus TOTP called MFA | Sender-constrained token with audience and lifetime limits [R26] [R33] |
| MFA on interactive login only | One identity provider; block legacy protocols and password grants; external user-agent for native apps [R26] [R34] |
| API trusts any token from the identity provider | Check `acr`, `amr` and `auth_time`; step up through RFC 9470 [R14] [R31] |
| MFA at login with long bearer tokens | Short tokens, refresh rotation, sender constraint, revocation [R26] [R41] |
| "MFA stops consent phishing" | Consent policy and app governance [R43] |
| "MFA stops device-code phishing" | Block the flow, restrict scopes, monitor sign-ins [R37] |
| SMS or legacy Approve/Deny prompts | FIDO2 or passkey; number matching as an interim step [R35] [R44] |
| Alerts on interactive logins only | Monitor non-interactive, token and enrolment events [R41] [R37] |

## What the standards separate

| Mechanism | What it does | What it does not do |
|---|---|---|
| AAL2 and AAL3 [R30] | AAL2 requires replay-resistant authenticators and at least one phishing-resistant option; AAL3 requires phishing-resistant, hardware-protected, non-exportable keys | Authenticate a service account |
| Phishing resistance [R30] [R35] | Cryptographic binding to the verifier through WebAuthn or client-certificate TLS | Stop token theft or push bombing |
| Rate limiting [R30] [R14] | Limit failed attempts and push prompts | Prove that the user intended the approval |
| Reauthentication [R30] | AAL2: overall timeout of no more than 24 hours, inactivity of no more than 1 hour. AAL3: 12 hours overall, 15 minutes idle | Enforce MFA on every request |
| OAuth Security BCP [R26] | Password grant prohibited; PKCE; sender-constrained tokens; refresh token rotation; audience restriction | Define MFA |
| Step-up [R31] | `insufficient_user_authentication` with `acr_values` or `max_age`; `acr` and `auth_time` are fixed at authentication time | Apply MFA on every call |
| Native apps [R34] | External user-agent, no embedded webviews, PKCE | Let a mobile app call an API with stored passwords |
| API keys and client credentials [R32] [R13] | Client credentials grant for confidential clients; API keys for API client authentication | Authenticate a person |
| Workload identities [R40] [R46] | Conditional Access can block on location, risk or authentication context; AWS MFA-protected API access uses temporary credentials | Apply user MFA to a service principal |

## Signals that separate a working design from a decorative one

Every authentication path is known and enforces the same strength. Every token has an audience and a lifetime. Every human session has an authentication context that the resource server can check. Every machine has a credential that does not live in a file the machine can read and copy. Every MFA enrolment, reset and exclusion has an owner and an alert.
