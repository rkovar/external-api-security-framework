# P-06 The parser that trusts its input

**Domain:** API-05 Input, output and injection resistance  
**Controls:** API-05.1, API-05.2, API-05.3, API-05.4, API-05.5, API-05.6

## The anti-pattern

The API accepts a JSON body, an XML document, a GraphQL query or a file upload and passes it to a parser, a template engine or a database without schema enforcement. Errors return stack traces. The WAF is the only thing standing between the parser and the internet, and it is tuned for last year's payloads.

## The real-world case

The ARTEX exploit list is ordinary: SQL injection, server-side template injection, XXE, SSRF, command injection and anonymous file upload, followed by MySQL log poisoning to plant web shells [R6][R7]. None of these is novel. Machine speed raises the cost of shipping them, because the time between a probe and a working exploit is measured in seconds.

## Target configuration

- Validate every request and response against a strict schema at the gateway and again in the service; reject unknown fields and enforce types, lengths and formats.
- Use parameterized queries or an ORM; never concatenate input into a query, a template or a shell command.
- Disable external entities and DTDs in XML parsers; cap document size and nesting depth.
- Constrain server-side egress with an allow-list; block access to cloud metadata endpoints and internal ranges from any fetcher.
- Validate uploads by content type, extension and magic bytes, scan them, store them outside the web root and never execute them.
- For GraphQL, disable introspection in production, enforce query depth and complexity limits, and apply the same authorization checks per field.

## How to test

- Run SAST, SCA and API-aware DAST on every release; authenticated scans at two privilege levels.
- Send an XXE payload, a template injection string and a SQL injection string to every parameter, including headers and path segments.
- Point an SSRF test at the cloud metadata address and at an internal service; both must be blocked and alerted.
- Upload a polyglot file and a file with a double extension; confirm quarantine, storage location and content-type handling.

## What success looks like

- Zero critical injection findings in the release gate; highs have an owner and a date.
- SSRF and XXE payloads are blocked at the service, not only at the WAF.
- Uploads are quarantined, scanned and never served from an executable path.

## Verification

**External scanning (Direct).** Authenticated DAST covers SQL injection, cross-site scripting, some SSTI, XXE, SSRF and upload handling. It is the strongest scanner contribution in the framework.

- Authenticated scan of every API route at two privilege levels
- Check plugin coverage for SSTI, XXE, SSRF and file upload
- Review for false negatives on JSON and GraphQL endpoints

**Agentic red team, ARTEX-class (Direct).** Its exploit modules cover this class and will chain injection to a shell or a data read.

- Run in an isolated environment with a test database
- Review which payloads succeeded and which were blocked by the service rather than the WAF
- Check for web-shell persistence

**Other evidence.** SAST, SCA and fuzzing in the pipeline

## Standards anchors

OWASP API7:2023, API8:2023, API10:2023; OWASP ASVS 5.0 V1, V5, V12; NIST SP 800-228 REC-API-5

