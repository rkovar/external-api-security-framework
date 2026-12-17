# P-19 The factor that lives with the workload

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-02.4, API-03.4, API-03.5, API-03.6, API-03.7

## The anti-pattern

A policy says "MFA for all accounts", so it is applied to service accounts and CI jobs. The implementation puts a TOTP seed in a CI variable, a Kubernetes secret or a password manager and gives it to the workload, or copies it to every engineer on the team. A second variant calls an API key plus a TOTP seed, or a client secret plus a shared HMAC key, "two-factor API access". There is no human to answer a prompt, the seed travels with the workload, and possession by any holder satisfies the factor.

## The real-world case

Microsoft's workload identity guidance states that workload identities "can't perform multifactor authentication" and that they "need to store their credentials or secrets somewhere" [R40]. AWS's MFA-protected API access is narrower than its name: it requires temporary credentials obtained through `AssumeRole` or `GetSessionToken` with an MFA code and device identifier, and long-term access keys, root credentials, U2F security keys and federated users cannot use it [R46]. GitGuardian counted 28.65 million new hardcoded secrets in public GitHub commits in 2025, and over 64% of secrets it confirmed valid in 2022 were still valid in January 2026 [R48]. Those are vendor-reported counts from public-repository scanning, so they are a lower bound for what exists inside private environments. A TOTP seed stored beside the API key is one more secret in that count.

## Target configuration

- Do not give a non-human identity an authenticator. Workloads use workload identity federation, mutual TLS or platform-managed identities with credentials the platform issues and rotates.
- Remove shared TOTP seeds from CI variables, secret stores and password managers. Per-person authenticators belong to people, not to pipelines or teams.
- Keep workload credentials short-lived, consistent with API-03.7 (24 hours or less), and scope each to a single API and environment.
- Use API keys only as client identifiers, never as user authentication. Use the client credentials grant only for confidential clients [R32].
- If a human must approve a workload credential, make the approval a step-up authentication for that human. Do not hand the factor to the workload.
- When the goal is to make a stolen token less useful, use sender-constrained tokens and call that what it is. "MFA for an API key" is a category label, not a control.

## How to test

- Export every authenticator registered in the identity provider and match it to the identity inventory. Any authenticator on a service account, CI runner or bot is a finding.
- Search repositories, history, CI variable stores and secret vaults for TOTP seeds, shared HMAC keys and duplicated secrets. Block the build on a high-confidence match.
- Authenticate as a service account with a TOTP generated from the stored seed and confirm that it works without any human action.
- Attempt the password grant and confirm the token endpoint rejects it [R26].
- Check that a client credentials request is accepted only from a confidential client.

## What success looks like

- Zero authenticators registered to non-human identities.
- 100% of workload credentials are federated, mTLS-bound or platform-managed, and 24 hours or less.
- Zero TOTP seeds or shared secrets in code, configuration, CI variables or shared vaults.
- 100% of secret scans run on every merge and block release on a critical finding.

## Verification

**External scanning (Partial).** Secret scanning finds TOTP seeds and hardcoded credentials in repositories and CI stores. It cannot see whether a seed is registered as a factor or who holds a copy.

- Run secret scanning across every repository, including full history and CI configuration
- Match every match against the authenticator inventory

**Agentic red team, ARTEX-class (Partial).** It will use a planted seed or credential if one is supplied, but it cannot judge whether the workload design is wrong.

- Plant a TOTP seed in a test client and task the agent to authenticate as the service account
- Confirm whether the login succeeds without a human

**Other evidence.** Authenticator inventory reconciliation, credential issuance audit, client-type test

## Standards anchors

OWASP API2:2023; OWASP ASVS 5.0 V6, V9; RFC 6749 section 4.4; NIST SP 800-228 REC-API-11; NIST SP 800-63B-4
