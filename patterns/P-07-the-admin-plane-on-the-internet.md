# P-07 The admin plane on the internet

**Domain:** API-08 Platform and configuration hardening  
**Controls:** API-08.1, API-08.2, API-08.3, API-08.4, API-08.5, API-08.6

## The anti-pattern

The API is behind a gateway, but the management console, the Kubernetes dashboard, the Kudu/SCM endpoint or the actuator interface is reachable from the internet with a default or weak credential. The gateway protects the front door; the administrative entrance is propped open.

## The real-world case

ARTEX abused Kudu administrative APIs to execute commands, planted JSP and PHP web shells and used management interfaces that had been left exposed [R6]. The same reporting found more than 1,600 exposed ARTEX consoles, a reminder that operators make the same mistake as victims [R8]. The management plane is the highest-value target in any API estate because it controls the service without needing to exploit it.

## Target configuration

- Place every management interface on a private network reachable only through zero trust access or a bastion with MFA; never publish it on a public DNS name.
- Remove default accounts and credentials; enforce MFA and short session lifetimes for administrative access.
- Harden hosts and platforms to CIS Benchmarks and scan for drift daily; a drifted configuration is a finding, not a ticket.
- Keep the API-aware WAF in front of the service, but do not treat it as the control that compensates for an exposed admin plane.
- Run containers with minimal images, read-only file systems where possible, and admission control that blocks unsigned or vulnerable images.

## How to test

- Scan the external estate for administrative paths (/admin, /kudu, /actuator, /swagger, /graphql, /console) and record every response.
- Attempt default credentials against management interfaces from outside the network; the connection should not exist, let alone authenticate.
- Run a CIS Benchmark scan and compare the result with the last scan; drift older than seven days is a failure.
- Check that web shells cannot be written: verify file-system permissions, upload paths and execution policies on the web root.

## What success looks like

- Zero management interfaces reachable from the internet without zero trust access.
- CIS Benchmark compliance at the agreed profile, with drift remediated within seven days.
- No default credentials anywhere in the estate, evidenced by a configuration scan rather than an attestation.

## Verification

**External scanning (Direct).** Attack surface management and service discovery find Kudu, actuator, dashboards, default pages and exposed consoles.

- Scan for /kudu, /actuator, /admin, /console, /swagger and /.git
- Check default credentials on discovered management interfaces
- Fingerprint versions against known-vulnerable builds

**Agentic red team, ARTEX-class (Direct).** It scans management interfaces and default credentials as part of its normal playbook.

- Include management hostnames in the scope file
- Review its findings for exposed admin planes and web shells
- Check whether it can write a file to the web root

**Other evidence.** CIS Benchmark audit and configuration drift scan

## Standards anchors

OWASP API8:2023; CIS Controls v8.1 4.x, 12.x; NIST SP 800-53r5 CM-6, CM-7; ISO/IEC 27001:2022 A.8.9, A.8.20

