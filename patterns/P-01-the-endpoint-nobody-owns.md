# P-01 The endpoint nobody owns

**Domain:** API-01 Inventory, exposure and lifecycle  
**Controls:** API-01.1, API-01.2, API-01.3, API-01.5, API-01.6, API-01.7, API-02.7

## The anti-pattern

An API is reachable from the internet that no register lists, no team claims and no test covers. It may be a broker portal built by a business unit, an employee mobile backend inherited through an acquisition, or a UAT environment with a public DNS record. It authenticates, so it looks healthy in the gateway dashboard.

## The real-world case

The South Korean intrusions did not start at the flagship mobile banking API. They started at a broker-facing loan progress inquiry service and an employee mobile work-support system, both peripheral to the main estate [R7][R9]. ARTEX spent its reconnaissance on exactly this kind of surface, probing more than 500 paths in bursts and finding management consoles that were never meant to be public [R8]. An endpoint that is not in the register is not covered by any control in this framework, however mature the rest of the programme is.

## Target configuration

- Build the register from observed traffic (gateway logs, load balancer logs, DNS, certificate transparency) and reconcile it to the CMDB, not the other way round.
- Keep a separate exposure register that maps every public hostname, IP and port to an API, its route and its owner; reconcile monthly against an independent external scan.
- Deny by default at the edge: a hostname that is not in the exposure register does not resolve to a production service.
- Prohibit internet-reachable non-production environments; any exception carries production-equivalent authentication, masked data, no production secrets and the same monitoring.
- Give every endpoint a named product owner and a security champion; an endpoint without an owner is an incident, not a backlog item.

## How to test

- Run an unauthenticated external scan of the institution's ASN and DNS estate monthly and diff the result against the exposure register.
- Attempt to reach a known UAT hostname from the public internet; record the result as evidence.
- Query the gateway for routes with no matching register entry and routes with no traffic in 90 days; both are findings.
- Ask two random product teams to name the owner of their external endpoints; a wrong answer is an inventory failure.

## What success looks like

- 100% of observed external endpoints map to a register entry with an owner and data classification.
- Zero unknown endpoints remain unresolved for more than 24 hours.
- Zero internet-reachable non-production endpoints, or a time-bound exception with compensating controls.

## Verification

**External scanning (Direct).** External attack surface management enumerates hostnames, certificates, ports and services. Compare what it finds with the exposure register. It proves exposure, not ownership.

- Certificate transparency and DNS enumeration for hostnames absent from the register
- Service and port scan of the institution's ASN for API-like endpoints and management paths
- Resolve non-production patterns (uat, staging, test) from the public internet

**Agentic red team, ARTEX-class (Direct).** Point it at the ASM output rather than the flagship API. Its directory fuzzing finds unlinked endpoints quickly; the finding is what it discovered that the register does not list.

- Run with a scope file built from ASM discoveries and a low-privilege account
- Compare the paths it found with the gateway routes and the register
- Record the time from start to first unregistered endpoint

**Other evidence.** Monthly ASM-to-register reconciliation; ownership attestation by product teams

## Standards anchors

OWASP API9:2023; NIST SP 800-228 REC-API-4.2, 4.3, 4.4, 8; CIS v8.1 1.1, 1.2, 16.1; ISO/IEC 27001:2022 A.5.9, A.8.9

