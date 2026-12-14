# P-11 The shadow zone called UAT

**Domain:** API-01 Inventory, exposure and lifecycle  
**Controls:** API-01.2, API-01.3, API-08.4, API-12.2

## The anti-pattern

The production estate is locked down. The UAT environment, built six months ago for a partner integration, has a public hostname, a copy of production data and a shared administrator password. It is not in the exposure register because it is not production, and it is not in the pen-test scope for the same reason.

## The real-world case

The CSA Labs analysis of the Korean intrusions describes staging and UAT systems as a pivot path, not a side note [R9]. ARTEX scanned peripheral systems first because they are where the controls are thinnest [R6]. A UAT environment with production data is a production breach waiting for a hostname to be discovered.

## Target configuration

- Do not expose non-production environments to the internet by default; require a documented exception approved by the CISO.
- Where an exception exists, apply production-equivalent authentication, WAF, rate limits and monitoring.
- Use synthetic or masked data in non-production; never copy production personal data without tokenization.
- Keep non-production DNS in a separate zone that is not discoverable from the production certificate transparency footprint.
- Include non-production in external scanning and penetration testing scope.

## How to test

- Enumerate non-production hostnames from certificate transparency, DNS and search engines, then attempt to reach them.
- Inspect a UAT database for production identifiers; a single real customer record is a finding.
- Attempt to authenticate to UAT with production credentials; shared credentials across environments are a finding.

## What success looks like

- Zero internet-reachable non-production environments, or a time-bound exception with production-equivalent controls.
- Zero production personal data in non-production without tokenization.
- Non-production is in the scope of every external scan and annual penetration test.

## Verification

**External scanning (Direct).** Attack surface management finds non-production hostnames; the web application scanner checks whether they require authentication.

- Resolve uat, staging and test hostnames from certificate transparency and DNS
- Check authentication and data exposure on each
- Compare with the exposure register

**Agentic red team, ARTEX-class (Direct).** It scans whatever is in scope. Put non-production in scope deliberately.

- Include UAT hostnames in the scope file
- Check whether it finds production data or shared credentials
- Record time to first authenticated access

**Other evidence.** Data inspection and credential separation check

## Standards anchors

OWASP API9:2023; CIS v8.1 4.x; PCI DSS 4.0.1 6.4.1 where card data is in scope

