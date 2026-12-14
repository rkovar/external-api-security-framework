# HKMA supervisory summary: external API security

**Institution:** [Institution name]  |  **Date:** [Date]  |  **Classification:** Internal

**Status:** draft for completion from the current-state assessment. Bracketed fields are institution-specific and must be populated before use; the structure and the commitments are not placeholders.

## 1. The ask

The HKMA circular of 2 June 2026 asks authorised institutions to critically review whether existing cyber defence controls remain sufficient on the assumption that the scale and speed of attacks will accelerate. It sets three expectations: a control sufficiency review, an assessment of third-party cyber resilience, and an uplift in incident response and recovery, including the STDB decision. It does not prescribe new controls.

## 2. Our position

We have adopted an external API security framework of 82 controls across 12 domains: 50 Baseline controls that are mandatory for every external API, 25 Intermediate controls for high-risk APIs, and 7 Advanced controls for the highest-risk estate. The framework is mapped to HKMA C-RAF 2.0, the PCICSO Code of Practice where we are designated, and the October 2026 AI supervisory guidance.

The design assumption is that valid credentials, not perimeter breaches, are the primary attack path, and that machine-speed attack requires controls that operate in minutes rather than days. The framework therefore emphasises short-lived and sender-constrained tokens, object-level authorization in the service, management-plane isolation, and automated containment.

Current state: [number] of [number] known external APIs triaged; [number] of the 50 Baseline controls evidenced as operating; [number] open exceptions, of which [number] expire within 90 days.

## 3. Material gaps

| Gap | Affected APIs | Risk | Owner | Remediation date |
|---|---|---|---|---|
| [Gap 1] | [Number or population] | [High / Medium / Low] | [Role] | [Date] |
| [Gap 2] | [Number or population] | [High / Medium / Low] | [Role] | [Date] |
| [Gap 3] | [Number or population] | [High / Medium / Low] | [Role] | [Date] |

The gaps are drawn from the triage checklist and the current-state assessment. Each has a named owner and a date; none is accepted without a compensating control.

## 4. Plan

**0 to 30 days:** complete the API and exposure registers; triage the highest-risk APIs; remove internet exposure from non-production; verify token lifetime, MFA coverage and revocation time on the top 20 APIs; hunt for ARTEX indicators and server-originated LLM API egress.

**31 to 90 days:** object-level and function-level authorization tests in CI for the highest-risk APIs; mutual TLS for machine-to-machine partner access; removal of static secrets; per-identity rate limits and record caps; identity anomaly detection; incident response playbooks and a tabletop.

**3 to 12 months:** FAPI 2.0 migration for open banking and partner delegated access; security gates on every API repository; behavioural throttling and deception assets; automated containment; agent identity, delegation and MCP governance.

**12 to 24 months:** continuous control monitoring with automated evidence; annual agentic adversarial exercise; integration of API controls into the PCISCO security management plan, risk assessment and audit cycle.

## 5. Evidence available at each stage

| Stage | Evidence | Date |
|---|---|---|
| Now | Framework, control register, triage results for the highest-risk APIs, current-state assessment | [Date] |
| 30 days | Control sufficiency review, ARTEX-specific threat assessment, remediation roadmap with owners | [Date] |
| 60 days | Third-party API assessments for critical providers, concentration analysis, contractual security schedules | [Date] |
| 90 days | Incident response playbooks and tabletop results, containment time metrics, AI use-case inventory | [Date] |
| 12 months | Token lifetime and revocation test results, FAPI migration status, KRI trend, independent penetration test | [Date] |

## 6. What we are not claiming

This is not a compliance attestation, and a green control matrix is not evidence that every control operates. The scope is external APIs; internal APIs are covered by a separate baseline. Incident details in the threat assessment are drawn from public reporting, and the attributions are the reporters', not ours.

## 7. Engagement

We are treating this as a voluntary position paper with evidence, and would welcome a walkthrough of the framework, the register and the current-state assessment. [Name and role of the accountable executive]
