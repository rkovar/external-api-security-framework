# P-18 The data you did not need to return

**Domain:** API-06 Data protection and privacy  
**Controls:** API-06.2, API-04.3, API-06.4, API-07.2

## The anti-pattern

The endpoint returns the whole customer object because it was easier than designing a response schema. Internal identifiers, risk scores, branch codes and full account numbers travel to the client. Pagination is optional, so a single session can pull the entire table. Error messages include the SQL that failed.

## The real-world case

About 67,000 individuals' personal data was exfiltrated in the Korean intrusions [R9]. Mass record reads are only possible when the API returns more than the caller needs and allows unlimited pagination [R7]. Data minimisation is not a privacy nicety; it is the control that decides how much a successful request is worth to the attacker.

## Target configuration

- Define a response schema per endpoint and per caller role; serialize only the declared fields.
- Annotate every field in the specification as public, internal or restricted, with its sensitivity and lawful basis.
- Enforce pagination and per-session record caps; make bulk export a separate, audited operation with its own approval.
- Keep internal identifiers, stack traces and SQL out of responses and error messages.
- Tokenize or mask account numbers and personal identifiers unless the caller has a documented need for the full value.

## How to test

- Compare a live response with the declared schema; any undeclared field is a finding.
- Fuzz for mass assignment by adding fields to the request and checking whether they are reflected or persisted.
- Attempt to retrieve more than the record cap in one session; the server must stop the session, not the UI.
- Trigger errors and inspect the response for stack traces, SQL and internal paths.

## What success looks like

- Zero undeclared fields in production responses.
- Zero personal data or internal identifiers in error responses.
- Record caps and pagination limits enforced server-side and evidenced by test.

## Verification

**External scanning (Partial).** A web application scanner can inspect responses for excessive data and PII patterns, but field-level classification is a review.

- Inspect responses for undeclared fields and PII patterns
- Check error responses for stack traces and SQL
- Attempt pagination beyond the cap

**Agentic red team, ARTEX-class (Partial).** It will collect what it can. Review the data it exfiltrated for fields that should not have been returned.

- Review the exfiltrated data for internal identifiers and PII
- Check whether record caps stopped it
- Check error output for internals

**Other evidence.** Schema comparison and response review

## Standards anchors

OWASP API3:2023, API4:2023; OWASP ASVS 5.0 V8, V16; PCI DSS 4.0.1 3.x, 6.5

