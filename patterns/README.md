# Pattern catalogue

Twenty-two recurring API security failures, each mapped to controls in the register. Every card has the same six parts: the anti-pattern, the real-world case, the target configuration, how to test it, what success looks like, and the standards anchors. Each card also carries a verification block that separates what external scanning can evidence from what an ARTEX-class red team can test, and names the evidence that neither method can produce.

| ID | Pattern | Domain | External scan | ARTEX red team | Controls |
|---|---|---|---|---|---|
| P-01 | The endpoint nobody owns | API-01 | Direct | Direct | API-01.1, API-01.2, API-01.3, API-01.5, API-01.6, API-01.7, API-02.7 |
| P-02 | The gateway that authenticates but does not authorize the object | API-04 | Partial | Direct | API-04.1, API-04.2, API-04.3, API-04.4, API-04.7 |
| P-03 | The token that outlives the breach | API-03 | None | Partial | API-03.1, API-03.2, API-03.3, API-03.4, API-03.8 |
| P-04 | The credential in the code | API-03 | Partial | Direct | API-02.4, API-03.5, API-03.6, API-03.7 |
| P-05 | The business flow with no brakes | API-04 | None | Partial | API-04.5, API-04.6, API-07.1, API-07.2, API-07.4 |
| P-06 | The parser that trusts its input | API-05 | Direct | Direct | API-05.1, API-05.2, API-05.3, API-05.4, API-05.5, API-05.6 |
| P-07 | The admin plane on the internet | API-08 | Direct | Direct | API-08.1, API-08.2, API-08.3, API-08.4, API-08.5, API-08.6 |
| P-08 | The partner with tenant-wide rights | API-10 | None | Partial | API-10.1, API-10.2, API-10.3, API-10.5, API-10.6, API-03.6, API-04.8 |
| P-09 | The agent with ambient authority | API-11 | None | Partial | API-11.1, API-11.2, API-11.3, API-11.4, API-11.5, API-11.6, API-11.7 |
| P-10 | The alert nobody can action in five minutes | API-09 | None | Direct | API-09.1, API-09.2, API-09.3, API-09.4, API-09.5, API-09.6, API-09.7 |
| P-11 | The shadow zone called UAT | API-01 | Direct | Direct | API-01.2, API-01.3, API-08.4, API-12.2 |
| P-12 | The unsigned assertion | API-03 | None | Partial | API-03.1, API-03.3 |
| P-13 | The rate limit that counts requests, not behaviour | API-07 | Partial | Partial | API-07.1, API-07.2, API-07.3, API-07.4, API-07.6, API-07.7 |
| P-14 | The log you cannot use | API-09 | None | Partial | API-09.1, API-09.2, API-06.4, API-12.1 |
| P-15 | The exception that never expires | API-12 | None | Indirect | API-12.7, API-01.5, API-12.5, API-12.6 |
| P-16 | The pen test that tests the flagship | API-12 | Partial | Direct | API-12.2, API-12.3, API-12.4 |
| P-17 | The change that bypasses review | API-02 | Partial | Partial | API-02.2, API-02.7, API-01.4, API-12.1 |
| P-18 | The data you did not need to return | API-06 | Partial | Partial | API-06.2, API-04.3, API-06.4, API-07.2 |
| P-19 | The factor that lives with the workload | API-03 | Partial | Partial | API-02.4, API-03.4, API-03.5, API-03.6, API-03.7 |
| P-20 | The MFA that stops at the login page | API-03 | None | Partial | API-03.1, API-03.3, API-03.8 |
| P-21 | The phishing that MFA does not stop | API-03 | None | Partial | API-03.1, API-03.2, API-03.3, API-09.4, API-10.5 |
| P-22 | The push prompt that never stops | API-03 | None | None | API-03.8, API-09.4, API-09.5, API-12.6 |

## How to use a card

The anti-pattern is written to be recognisable in an architecture review. The real-world case is the evidence that it happens. The target configuration is vendor-neutral; add the institution's product-specific settings underneath it. The test is the evidence that the control operates, not that it exists. The success criteria are the thresholds for a control dashboard.

The verification labels are **Direct**, **Partial** and **None**. Direct means the method can produce primary evidence for that pattern. Partial means it produces supporting evidence or finds symptoms, not the control itself. None means it cannot see the control, and a clean result from that method is not evidence. Four patterns are directly scan-verifiable; eight are directly testable by an ARTEX-class red team. The four MFA cards added in v1.3 are mostly protocol tests and configuration reviews; the crosswalk in `MFA-api-access.md` maps the 14 MFA anti-patterns to cards. The overlap is not complete, which is the point.
