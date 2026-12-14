# P-15 The exception that never expires

**Domain:** API-12 Assurance, testing and regulatory evidence  
**Controls:** API-12.7, API-01.5, API-12.5, API-12.6

## The anti-pattern

A legacy partner cannot support modern authentication, so the API stays on a long-lived key. A UAT environment needs a public hostname for a demo, so it stays exposed. Each exception was approved once, by someone who has since left, and none carries an expiry date or a compensating control. The risk register lists them as accepted, which is treated as permanent.

## The real-world case

No public incident isolates this failure, which is the point: it is the mechanism that keeps P-04 and P-12 alive long after the organisation knows better. The Korean estate did not lack knowledge of its weaknesses; it lacked a process that forced them to a decision [R6][R9]. An exception without an expiry is a control that has been silently repealed.

## Target configuration

- Every exception has a named owner, a business justification, compensating controls, an expiry date and a remediation plan.
- Expiry is enforced automatically: an expired exception escalates to the risk committee and the control is re-enabled or the service is blocked.
- Risk acceptance is time-bound and reviewed at least quarterly; permanent acceptance requires board approval and is reported as a residual risk.
- Compensating controls are tested like primary controls, with evidence and an owner.

## How to test

- Sample 20 exceptions from the register and check owner, expiry, compensating control and last review date.
- Search for controls that are disabled in configuration but not recorded as exceptions; those are the dangerous ones.
- Ask a control owner what happens when their exception expires; a blank look is a finding.

## What success looks like

- Zero expired exceptions in the register.
- 100% of exceptions have a tested compensating control and a named owner.
- Every exception appears in the quarterly risk report with its residual risk.

## Verification

**External scanning (None).** Exceptions are a governance artefact, invisible to a scanner.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Indirect).** It finds the controls that exceptions disabled. Correlate its findings with the exception register.

- Map every finding to an open exception
- Check whether the exception's compensating control worked

**Other evidence.** Exception register review and expiry test

## Standards anchors

ISO/IEC 27001:2022 clause 6.1, 10.2; HKMA C-RAF domain 1; PCICSO Code section 6.4 where designated

