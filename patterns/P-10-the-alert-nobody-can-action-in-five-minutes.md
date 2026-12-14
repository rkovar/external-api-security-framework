# P-10 The alert nobody can action in five minutes

**Domain:** API-09 Logging, detection and response  
**Controls:** API-09.1, API-09.2, API-09.3, API-09.4, API-09.5, API-09.6, API-09.7

## The anti-pattern

The SIEM has API alerts, but they fire on single events, not sequences. The playbook requires an analyst to open a ticket, confirm the alert and schedule a change. By the time the ticket is assigned, the attacker has created an administrator account, exfiltrated the data and moved on.

## The real-world case

ARTEX execution sequences ran in bursts of 2 to 25 seconds; one produced 27 events in 23 seconds [R7]. In one intrusion the actor reached deep system access in about 15 minutes [R7]. A detection and response process designed for human speed is not a control against this adversary; it is a record of the incident. The FBI recommends monitoring credential additions and role changes, hunting LLM API egress and preserving evidence [R6].

## Target configuration

- Emit structured API telemetry with request ID, identity, object, decision, client and latency; correlate it with identity-provider and cloud audit logs.
- Build detection use cases for burst velocity, sequential enumeration, credential testing, mass record access, new administrator accounts, consent changes and LLM API egress.
- Automate containment: revoke tokens, disable identities, block clients and isolate services from a high-confidence signal without waiting for a change window.
- Preserve evidence before containment: snapshot logs, tokens and session records in an immutable store.
- Define incident classification and regulator notification paths in advance, including the STDB decision.

## How to test

- Replay an ARTEX-like burst against a test environment and measure detection time and containment time separately.
- Run a tabletop in which the first signal is a token anomaly; test whether the on-call analyst can contain within five minutes using the documented playbook.
- Verify that containment actions are reversible and do not require the same approval chain as a production change.
- Check that the evidence needed for a regulatory notification survives the containment action.

## What success looks like

- Mean time to detect a high-confidence API attack is under 60 seconds.
- Mean time from signal to token revocation or client block is under five minutes.
- 100% of high-risk API events are logged with the fields needed to reconstruct a session.

## Verification

**External scanning (None).** Scanners generate findings, not sustained attack sequences. They cannot measure detection or containment time.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Direct).** Its value here is as a purple-team trigger: run it and measure what the SOC sees and how fast it contains.

- Run a time-boxed campaign and record MTTD and containment time
- Check whether the SOC identified the behaviour, not a signature
- Verify evidence preservation after containment

**Other evidence.** Replay test, tabletop, containment timing

## Standards anchors

OWASP API8:2023, API9:2023; NIST SP 800-53r5 AU-6, IR-4, SI-4; CIS v8.1 8, 13, 17; HKMA C-RAF domains 4 and 5

