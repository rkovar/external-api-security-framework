# P-17 The change that bypasses review

**Domain:** API-02 Secure design and secure development lifecycle  
**Controls:** API-02.2, API-02.7, API-01.4, API-12.1

## The anti-pattern

A sprint adds a new field to a response, a new scope to a token or a new route to the gateway. The change goes through code review but not security review, because the pipeline has no gate for API specification changes. The new field exposes an internal identifier; the new scope grants more than the feature needs.

## The real-world case

A hardcoded administrator password in a production SPA bundle is evidence that the release path did not scan built artefacts [R6]. Small changes are how estates drift from their design: each one is individually reasonable, and the aggregate is an API that no longer matches its threat model. Machine-speed attackers look for exactly this accumulated surface.

## Target configuration

- Diff the API specification on every pull request; a change to a route, scope, field or authentication scheme triggers security review.
- Make the specification a release artefact: versioned, signed and published to the developer portal.
- Require security sign-off for new endpoints, scopes, data fields, rate-limit changes and authentication changes.
- Review emergency changes within 24 hours and record the reviewer, the risk and the follow-up.
- Block release when the specification, the implementation and the tests disagree.

## How to test

- Open a branch that adds a response field and a scope; confirm the pipeline blocks it pending security review.
- Compare the deployed gateway routes with the published specification; differences are findings.
- Sample ten emergency changes and check that each has a retrospective review.

## What success looks like

- 100% of specification changes have a security review record.
- Zero unreviewed routes, scopes or fields in production.
- Emergency changes are reviewed within 24 hours, evidenced by the change record.

## Verification

**External scanning (Partial).** Repeated scans can diff the external API surface over time and flag new routes, but they cannot see the change record.

- Diff the external surface month to month
- Flag new hostnames, routes and methods
- Compare with the change register

**Agentic red team, ARTEX-class (Partial).** New endpoints are discovered by it. Compare its discoveries with the change record.

- Run it after a release and compare discovered routes with the specification
- Check whether a new field or scope was reviewed

**Other evidence.** Specification diff in CI and change record sampling

## Standards anchors

OWASP API9:2023; NIST SP 800-228 REC-API-1 to 4; CIS v8.1 16.x; PCI DSS 4.0.1 6.5

