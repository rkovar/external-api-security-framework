# API Triage Checklist

**Purpose:** a 30-minute assessment per API, used to decide what needs remediation now and what needs the full control assessment. Ten checks, each red, amber or green.

**Status:** This is an assessment overlay, not a new standard. Where the institution's existing API, secure coding or platform standard defines the requirement, the check tests whether that standard is implemented; the internal standard remains the normative source. Where no internal standard exists, the Baseline controls in `register/controls.csv` are the reference.

**Scope:** external APIs. Internal APIs are covered by a separate baseline. The checklist is deliberately tier-agnostic; the tiering workstream decides which APIs graduate from triage to the full 82-control assessment.

## The ten checks

| # | Check | Red | Amber | Green |
|---|---|---|---|---|
| 1 | Registered and owned | No register entry | Entry exists but no named owner or data classification | Entry with owner, data classification and lifecycle state |
| 2 | Behind the gateway | Direct internet path that bypasses the gateway | Gateway used, but with a documented bypass for some routes | All routes through a deny-by-default gateway |
| 3 | Authenticated | Anonymous access to a non-public function | API key only, or shared credentials | OAuth, mTLS or workload identity with short-lived credentials |
| 4 | Object authorization tested | No test exists | Some endpoints tested, or tested at one privilege level only | Automated two-account horizontal and vertical tests pass |
| 5 | Token lifetime and revocation | Over 60 minutes, no expiry, or no revocation path | 15 to 60 minutes, revocation untested | 15 minutes or less for high-risk scopes, revocation tested within five minutes |
| 6 | Rate limits | None | IP-based only | Per identity and per route, with behavioural throttling |
| 7 | Schema validation | No schema, or unknown fields accepted | Partial validation at the gateway only | Strict schema at gateway and service, unknown fields rejected |
| 8 | Logging | No identity or object fields | Partial fields, or logs writable by the application | Structured logs with request ID, identity, object, decision and outcome |
| 9 | Dependency and vulnerability scan | No SBOM or scan | Scan exists with open critical findings | SBOM plus no open critical findings, or a dated exception |
| 10 | Test evidence | None | Manual test only, older than 12 months | Current DAST, penetration test or CI test evidence |

## How to score

- **Any red** means remediate before the full assessment. Record the finding and give it an owner and a date.
- **Amber** means the API can proceed to assessment with a dated remediation plan.
- **All green** means the full assessment can be sampled rather than exhaustive.

Record the data classification alongside the result. Prioritisation rules between APIs are set by the tiering workstream, not by this checklist.

## What this checklist is not

It is not a substitute for the 82-control assessment, which remains the instrument for high-risk APIs. It is not a compliance attestation. It does not replace the internal standard; it tests whether the internal standard is operating.

## Template

`api-triage-template.csv` has one row per API and the columns needed to record the result. The red and amber counts and the overall RAG can be calculated in the team's tooling.
