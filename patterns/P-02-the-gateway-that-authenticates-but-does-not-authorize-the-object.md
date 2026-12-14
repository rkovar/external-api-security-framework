# P-02 The gateway that authenticates but does not authorize the object

**Domain:** API-04 Authorization and business logic  
**Controls:** API-04.1, API-04.2, API-04.3, API-04.4, API-04.7

## The anti-pattern

The gateway validates the token, checks the scope and forwards the request. The service then looks up the record by the identifier in the URL and returns it. Authentication is enforced; authorization is assumed. Any valid user can read another customer's loan application by changing one number.

## The real-world case

Broken object-level authorization is the most common API failure in the OWASP taxonomy [R13], and it was one of the paths into the Korean loan services: a broker-facing inquiry endpoint returned applications that did not belong to the caller [R7][R9]. ARTEX exploited insecure direct object references alongside missing authentication on Web APIs [R6]. The gateway cannot fix this, because the gateway does not know who owns the object. The decision has to be made where the data is.

## Target configuration

- Enforce object ownership and tenant scoping in the service on every request, using a policy decision point or an equivalent library, with deny-by-default semantics.
- Treat the object identifier as untrusted input: resolve it through an ownership check, never by direct lookup.
- Separate function-level authorization (can this role call this operation) from object-level authorization (can this subject act on this object).
- Filter response fields by the caller's entitlements; a field the caller cannot see should not be serialized, not hidden by the UI.
- Log the authorization decision with subject, object, action and outcome so that a denied or anomalous access can be reconstructed.

## How to test

- Create two accounts at the same privilege level, capture a request from one and replay it with the other's token while substituting object identifiers.
- Repeat vertically: replay a low-privilege token against every administrative operation and record the response codes.
- Run the object-identifier substitution as an automated test in CI for every endpoint that accepts an identifier, and block the release on failure.
- Fuzz identifiers (sequential, UUID, encoded, negative) and confirm that denials are consistent and do not leak existence.

## What success looks like

- 100% of object-referencing endpoints have an automated horizontal and vertical access test.
- Zero cross-tenant or cross-customer object reads in test and in production monitoring.
- Every denial is logged with enough context to distinguish an attack from a broken client.

## Verification

**External scanning (Partial).** An authenticated web application scan can replay a recorded session, but it does not know which object belongs to which user. Object-level authorization needs two identities and a comparison that scanners do not perform.

- Authenticated scan at two privilege levels; compare findings between them
- Flag verbose authorization errors that leak object existence
- Identify endpoints that return object identifiers in bulk

**Agentic red team, ARTEX-class (Direct).** This is the behaviour it was built for. With a valid low-privilege account it substitutes object identifiers and reports cross-tenant reads.

- Two accounts at the same privilege in different tenants; review its IDOR findings
- Replay the low-privilege token against administrative operations
- Record the time from first request to a successful cross-tenant read

**Other evidence.** Two-account authorization tests in CI, blocking the release

## Standards anchors

OWASP API1:2023, API3:2023, API5:2023; OWASP ASVS 5.0 V8; NIST SP 800-228 REC-API-6.1

