# P-05 The business flow with no brakes

**Domain:** API-04 Authorization and business logic  
**Controls:** API-04.5, API-04.6, API-07.1, API-07.2, API-07.4

## The anti-pattern

A loan application, beneficiary change or disbursement endpoint enforces authentication and rate limits but no business limits. The same account can submit a thousand applications, change a beneficiary and transfer immediately, or probe amount bands until one succeeds. The API is working as designed; the design has no brakes.

## The real-world case

The Korean intrusions abused loan inquiry and application flows at machine speed [R9]. Unrestricted access to sensitive business flows is a separate OWASP category for a reason [R13]: technical controls see valid requests, while the loss is financial or reputational. An agent does not need to break authentication if it can use the business process faster than a human can review it.

## Target configuration

- Enforce velocity, amount-band and frequency limits server-side, per customer, per device and per beneficiary, not only per IP.
- Apply a cooling period to new beneficiaries and high-risk payees, with out-of-band confirmation before the first payment.
- Require maker-checker or dual approval for high-impact operations, with break-glass access time-bound and reviewed.
- Bind high-value transactions to the customer's intent with a signed request or nonce plus timestamp, and verify app integrity where a mobile client is used.
- Set per-session record caps and pagination limits so that a single session cannot enumerate the customer base.

## How to test

- Script a new-customer loan application burst at ten times normal velocity and confirm that the server blocks it, not the UI.
- Change a beneficiary and attempt an immediate transfer; the cooling period must hold.
- Walk the amount bands at their boundaries (just below, at and just above each threshold) and confirm consistent decisions.
- Replay a signed transaction request with a modified amount; intent binding must reject it.

## What success looks like

- Business limits are enforced in the service and evidenced by a test that bypasses the client.
- Anomalous flows are blocked or queued for review within one minute.
- No single account or device can exceed the published caps without a documented, time-bound exception.

## Verification

**External scanning (None).** Scanners do not submit loan applications, change beneficiaries or walk amount bands. A scanner will report the endpoint healthy while the flow is abused.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Partial).** It can be tasked with business-flow abuse if given a valid account and a goal, but generic ARTEX is reconnaissance and exploitation, not fraud simulation.

- Give it a customer account and the goal to submit as many applications as possible
- Observe whether server-side velocity limits stop it
- Check whether it discovers amount-band boundaries

**Other evidence.** Scripted abuse case, fraud analytics, boundary tests

## Standards anchors

OWASP API6:2023, API4:2023; HKMA C-RAF 3.2; PCI DSS 4.0.1 where card data is in scope

