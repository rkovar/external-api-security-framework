# P-04 The credential in the code

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-02.4, API-03.5, API-03.6, API-03.7

## The anti-pattern

An administrator password, API key or connection string sits in a JavaScript bundle, a mobile binary, a CI variable or a configuration repository. It works, so nobody rotates it. It is invisible to the scanner because the scanner only looks at source code, not at what is served to the browser.

## The real-world case

ARTEX found hardcoded administrator passwords in single-page application bundles and used weak administrative credentials to move laterally [R6]. These are not sophisticated exploits; they are the reward for shipping secrets with the client. The Korean cases show how quickly that reward compounds: a credential that grants administrative access removes the need to exploit anything else.

## Target configuration

- Scan source, built artefacts and container images for secrets on every commit and every release; a finding blocks the build.
- Never ship a secret to a browser or mobile client. Anything in a bundle is public, including source maps and comments.
- Replace static secrets with workload identity federation or a secrets manager issuing credentials of 24 hours or less.
- Rotate API keys at least every 90 days, scope them to one API and one environment, and hash them at rest.
- Inventory every non-human identity with owner, purpose, scopes, last-used date and expiry; disable orphaned identities within 30 days.

## How to test

- Download the production JavaScript bundle and run entropy and pattern analysis on it; do the same for the mobile binary.
- Rotate a production credential and confirm that no service breaks, which proves nothing still depends on the old value.
- Search CI variables and repository history for secrets; a clean current branch is not evidence.
- Review the non-human identity inventory against the identity provider; every credential without an owner is a finding.

## What success looks like

- Zero secrets in built artefacts, verified by an automated release gate.
- 100% of workloads use short-lived credentials or a secrets manager.
- Every non-human identity has an owner and a last-used date; orphaned identities are disabled within 30 days.

## Verification

**External scanning (Partial).** It can fetch the single-page application bundle and flag high-entropy strings, but it cannot see repositories, CI variables or mobile binaries.

- Download production JavaScript bundles and run entropy and secret patterns
- Check source maps and comments for credentials
- Look for exposed .env, .git and configuration files

**Agentic red team, ARTEX-class (Direct).** Reported ARTEX behaviour includes parsing SPA bundles for credentials. Run it against the web tier and review what it extracts and reuses.

- Task it to enumerate and parse JavaScript bundles for credentials
- Check whether it finds an administrative credential and uses it
- Record the time from bundle download to authenticated administrative access

**Other evidence.** Secret scanning of source and built artefacts in CI

## Standards anchors

OWASP API2:2023, API8:2023; NIST SP 800-228 REC-API-11; CIS v8.1 16.x

