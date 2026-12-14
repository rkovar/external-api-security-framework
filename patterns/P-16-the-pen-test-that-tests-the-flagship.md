# P-16 The pen test that tests the flagship

**Domain:** API-12 Assurance, testing and regulatory evidence  
**Controls:** API-12.2, API-12.3, API-12.4

## The anti-pattern

The annual penetration test covers the mobile banking API, the customer web portal and the main gateway. It does not cover the broker portal, the employee mobile backend, the partner integrations or UAT. The report is green, the board is reassured, and the periphery that the attacker will actually use has never been tested.

## The real-world case

The Korean intrusions entered through a broker loan-inquiry service and an employee mobile work-support system, not the flagship channel [R9]. A test scope that follows the org chart rather than the attack surface measures the wrong thing. The HKMA's Cyber Resilience Testing Framework is designed to test the institution, not its most polished product [R1].

## Target configuration

- Scope every external API population: customer, partner, broker, employee, mobile backend, machine-to-machine and agent/tool.
- Include non-production environments and business-logic abuse cases, not only technical vulnerabilities.
- Test at multiple privilege levels and across tenants; authenticated testing is the only way to find BOLA and BFLA.
- Run an agentic adversarial exercise annually under written rules of engagement, with scope, time limits and data-handling constraints.
- Commission second-line testing of the controls themselves, not only the applications.

## How to test

- Review the last three penetration test scopes against the seven populations; every gap is a finding.
- Ask whether the testers could reach UAT, the broker portal and the employee backend without special arrangements.
- Check whether the report contains business-logic findings or only technical ones; a clean report with no logic findings is suspicious.
- Run a purple-team exercise against the detection use cases in P-10.

## What success looks like

- 100% of external API populations are in scope at least annually.
- Every material finding has an owner, a date and a retest.
- The agentic exercise produces at least one detection gap that is fixed before the next cycle.

## Verification

**External scanning (Partial).** Attack surface management shows which populations exist; it cannot tell whether the penetration test covered them.

- Enumerate the seven populations from ASM and compare with the last penetration test scope

**Agentic red team, ARTEX-class (Direct).** Use it to test whether the periphery is in scope. If the red team's ARTEX run only covers the flagship, the pattern repeats.

- Review the rules of engagement for the seven populations
- Check whether UAT and the broker portal were reachable
- Compare findings with the annual penetration test report

**Other evidence.** Scope review and second-line testing

## Standards anchors

PCI DSS 4.0.1 11.4; NIST SP 800-53r5 CA-8; HKMA CRTF and C-RAF domain 6

