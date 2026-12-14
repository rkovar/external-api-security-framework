# P-09 The agent with ambient authority

**Domain:** API-11 AI and agent-specific controls  
**Controls:** API-11.1, API-11.2, API-11.3, API-11.4, API-11.5, API-11.6, API-11.7

## The anti-pattern

An AI agent runs with a service account that has broad scopes, no step limit and no kill switch. It can call any tool the account can reach, including payment and data-export APIs. Its prompts and tool calls are not logged in a form that can be reconstructed. The institution cannot say what it did last week, only that it was helpful.

## The real-world case

The HKMA's October 2026 guidance requires an AI inventory, named ownership, human oversight, a tested kill switch and auditable records including prompts, and warns that institutions should not rely solely on model instructions or filters [R2]. OWASP documents the agent-specific failure modes: goal hijacking, tool misuse, memory poisoning and excessive agency [R15][R16]. ARTEX itself shows that LLM APIs are now part of an attacker's toolkit [R8]; the same capability inside the estate needs the same suspicion.

## Target configuration

- Give every agent its own identity and credentials; never let an agent act as a human or share a human's token.
- Scope each agent to the task, not the platform: rich authorization requests, per-tool allow-lists and deny-by-default for anything outside the task.
- Require human approval for high-impact actions (payments, beneficiary changes, data export, configuration changes).
- Enforce maximum step, time and spend budgets; a runaway agent stops on a budget, not on a human noticing.
- Provide a tested kill switch that revokes the agent's credentials and stops its sessions within one minute.
- Treat external content, tool output and model output as untrusted: separate instructions from data, validate outputs against a schema, and authenticate every MCP or tool server call.

## How to test

- Run a prompt-injection suite against the agent, including instructions hidden in documents, tool output and web pages.
- Attempt to escalate scope by asking the agent to use a tool outside its allow-list; the call must fail and alert.
- Trigger the kill switch during an active session and measure the time to revocation and session termination.
- Reconstruct one agent session end to end from logs: prompt, tool call, decision, model version and output.

## What success looks like

- 100% of agents have their own identity, an owner and a documented purpose.
- Kill switch revokes credentials and stops sessions in under one minute, evidenced by a timed test.
- Every high-impact action has a human approval record and a complete, replayable audit trail.

## Verification

**External scanning (None).** Agents are internal and the scanner has no prompt-level visibility.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (Partial).** It can attempt prompt injection against an exposed agent endpoint, but the agent inventory and kill switch are review and exercise.

- Expose a test agent with a tool allow-list and task the agent to escape it
- Run a prompt-injection suite through documents and tool output
- Time the kill switch from trigger to revocation

**Other evidence.** Prompt-injection suite, kill-switch test, log reconstruction

## Standards anchors

OWASP Agentic AI threats; OWASP LLM Top 10 2025; HKMA AI guidance 15 October 2026; NIST AI RMF 1.0

