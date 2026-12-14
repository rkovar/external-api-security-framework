# P-14 The log you cannot use

**Domain:** API-09 Logging, detection and response  
**Controls:** API-09.1, API-09.2, API-06.4, API-12.1

## The anti-pattern

API logs exist, but they record a status code and a timestamp. There is no request ID, no identity, no object identifier and no authorization decision. When an incident is suspected, the team cannot tell which records were read, by whom, or whether the read was legitimate. The logs are also writable by the application account, so the attacker can clean up.

## The real-world case

Reconstructing a 27-events-in-23-seconds sequence requires correlated, structured telemetry [R7]. The Korean cases involved MySQL log poisoning to plant web shells [R6], which is only possible when the application can write to its own log files. A log that cannot answer who read what is not evidence; it is storage.

## Target configuration

- Log every request with request ID, timestamp, identity, client, route, object identifier, authorization decision and outcome.
- Ship logs to an append-only or WORM store with integrity controls; the application account must not be able to delete or modify them.
- Redact secrets and personal data at the source while keeping enough context to investigate.
- Retain high-risk API logs for the period required by regulation and by the institution's records policy.
- Alert on logging gaps, ingestion failures and schema changes, because an attacker who cannot delete logs may try to stop them.

## How to test

- Reconstruct one complete customer session from logs: login, token issuance, API calls, object reads and logout.
- Attempt to delete or modify a log record with the application account; the attempt must fail.
- Stop the log shipper for an hour and confirm that the gap is detected and alerted.
- Check that no secret or full personal data appears in logs or error responses.

## What success looks like

- 100% of high-risk API events carry the required fields and are queryable within five minutes.
- Logs are immutable to the application account, evidenced by a failed tamper test.
- A session can be reconstructed end to end in under 30 minutes during an incident.

## Verification

**External scanning (None).** The scanner cannot see log fields, retention or tamper resistance.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Partial).** Run it, then try to reconstruct the session from logs. The reconstruction is the test.

- Reconstruct one session from logs: identity, object and decision
- Attempt to delete a log record with the application account
- Check for gaps during the campaign

**Other evidence.** Log reconstruction, tamper test, retention check

## Standards anchors

OWASP ASVS 5.0 V16; NIST SP 800-53r5 AU-2, AU-3, AU-9; PCI DSS 4.0.1 10.x

