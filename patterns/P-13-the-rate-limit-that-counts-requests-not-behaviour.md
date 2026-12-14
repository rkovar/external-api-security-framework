# P-13 The rate limit that counts requests, not behaviour

**Domain:** API-07 Resource consumption and abuse resistance  
**Controls:** API-07.1, API-07.2, API-07.3, API-07.4, API-07.6, API-07.7

## The anti-pattern

The rate limit is 1,000 requests per minute per IP. The attacker rotates through a pool of residential proxies, stays under the limit on each, and enumerates the customer base at 50 requests per second. The dashboard is green because no single IP exceeded the threshold.

## The real-world case

ARTEX probed more than 500 paths in a burst and moved between requests in seconds [R8]. IP-based limits are trivially bypassed by proxy pools, and they punish legitimate users behind corporate NAT while missing distributed enumeration. The control has to bind to the identity and the behaviour, not the network address.

## Target configuration

- Rate-limit per authenticated identity, per route and per operation, with separate budgets for read, write and export.
- Add behavioural signals: velocity, error rate, sequential identifiers, off-hours activity, ASN reputation and device fingerprint.
- Use adaptive throttling that tightens limits when behaviour deviates, rather than a static threshold.
- Make enumeration expensive: randomized identifiers, consistent response times, no existence leaks in errors.
- Deploy canary tokens and decoy endpoints; any interaction is a high-confidence signal.

## How to test

- Send ten times the normal traffic from a single identity and confirm the server throttles before the WAF does.
- Run a low-and-slow enumeration from a rotating proxy pool and confirm behavioural detection fires.
- Check that a legitimate bulk client (a partner with an agreed quota) is not blocked by the same rule.
- Verify that 429 responses do not leak whether an object exists.

## What success looks like

- Distributed enumeration is detected and blocked within 60 seconds.
- No legitimate client exceeds its agreed quota without a documented exception.
- Rate-limit decisions are logged with the identity, route and signal that triggered them.

## Verification

**External scanning (Partial).** A web application scanner can send bursts and observe 429 responses, but distributed low-and-slow enumeration needs a custom script.

- Burst test per identity and per route
- Check 429 behaviour and whether it leaks object existence
- Test from multiple source addresses

**Agentic red team, ARTEX-class (Partial).** Its bursts will hit rate limits. Observe whether it is throttled or blocked, and whether it adapts.

- Run its directory fuzzing and record block timing
- Check whether it rotates sources or slows down
- Verify that blocking did not affect a legitimate partner client

**Other evidence.** Behavioural throttle test and enumeration test

## Standards anchors

OWASP API4:2023, API6:2023; NIST SP 800-228 REC-API-10 and Appendix C

