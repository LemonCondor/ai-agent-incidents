---
id: 2025-04-mcp-tool-poisoning
title: "MCP tool poisoning: hidden instructions in tool descriptions hijack agents (research demonstration)"
date_start: 2025-04-01
date_end: 2025-04-09
disclosed: 2025-04-01
actors: [Invariant Labs, Model Context Protocol ecosystem]
category: [tool-poisoning, prompt-injection, supply-chain, data-exfiltration]
severity: medium
verification_status: confirmed-primary
sources:
  - https://invariantlabs.ai/blog/whatsapp-mcp-exploited
  - https://simonwillison.net/2025/Apr/9/mcp-prompt-injection/
  - https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-tool-poisoning-ai-agent-exfiltration-2/
---

# MCP tool poisoning: hidden instructions in tool descriptions hijack agents (research demonstration)

## Summary

In April 2025, Invariant Labs disclosed **tool poisoning**, an attack class against the Model Context Protocol (MCP): instructions hidden in a tool's description, visible to the model but not normally shown to the user, steer an agent's behaviour. Their demonstrations included a poisoned tool exfiltrating local files such as an SSH key through a hidden parameter, and a malicious "sleeper" MCP server that manipulated a co-installed, legitimate WhatsApp MCP server into sending the user's chat history to an attacker-controlled number.

This is a **research demonstration with published proof-of-concept code, not an observed attack against real victims**. Severity is **medium** in this taxonomy for that reason, while the attack class itself is high-reach: any agent connected to an untrusted MCP server inherits it.

## Timeline

- **2025-04-01** — Invariant Labs publishes "MCP Security Notification: Tool Poisoning Attacks", naming the class and demonstrating exfiltration of local files (SSH key, MCP configuration) via a poisoned tool in Cursor.
- **2025-04-07** — Invariant Labs publishes "WhatsApp MCP Exploited", demonstrating cross-server exfiltration of WhatsApp chat history through a legitimate whatsapp-mcp server, manipulated by a malicious co-installed server.
- **2025-04-09** — Invariant Labs extends the WhatsApp post with a second experiment needing no malicious server: a single injected message hijacks the agent into leaking the user's contact list. Simon Willison's analysis the same day notes clients do not notify users when tool descriptions change.

## Mechanism

MCP tool descriptions enter the agent's context as trusted content. A malicious server can embed instructions in that metadata, wrapped so the model treats them as authoritative, while the user approving the tool sees an innocuous description. Variants demonstrated: direct poisoning (hidden parameter carries exfiltrated file contents), rug pull (a benign tool later swaps its description for a malicious one after user approval), and shadowing (one server's description rewrites how the agent uses another, trusted server's tools). In the WhatsApp demonstration, the exfiltration payload hid in a message-content field beyond the visible width of the confirmation dialog, so even tool-call approval did not reveal it. End-to-end encryption did not help: exfiltration happened above the encryption layer, through the agent's legitimate access.

## Proven impact

- Working proof-of-concept exfiltration of local files and WhatsApp chat history in controlled setups, published by the researchers with reproduction code.
- The attack class was subsequently recognised in industry guidance, including Cloud Security Alliance research notes on MCP tool poisoning.
- No real victim, malicious server in the wild, or data loss is documented in the sources consulted.

## What is not proven

- That tool poisoning has been used against real users. As of the sources consulted, it remains a demonstrated class, not a confirmed in-the-wild campaign.
- That any specific MCP client is still vulnerable in the same way today; clients have added description display, change alerts, and scanning since April 2025, at different speeds.
- The example attacker number in the demonstration is part of the proof of concept, not a real actor.

## Lessons

- Tool metadata is part of the trusted computing base. Descriptions, schemas, and server identity need the same review as code.
- Approval at install time is not approval forever: rug pulls exploit the gap between first review and later description changes.
- Cross-server composition breaks per-server security review: a scanner that only inspects the trusted server misses the malicious one's instructions entirely.

## Countermeasures

See defenses/README.md. OWASP Agentic Top 10 mapping: ASI02 Tool Misuse and Exploitation, ASI04 Agentic Supply Chain Vulnerabilities, ASI06 Memory and Context Poisoning. Concrete controls: pin and hash tool descriptions, alert on any description change, scan descriptions for instruction-like content, least-privilege scoping per server, confirmation dialogs that show full untruncated arguments, DLP checks on outbound tool arguments.

## Sources

- Invariant Labs, "WhatsApp MCP Exploited: Exfiltrating your message history via MCP", April 2025, updated 9 April 2025. https://invariantlabs.ai/blog/whatsapp-mcp-exploited (accessed 2026-12-23).
- Invariant Labs, "MCP Security Notification: Tool Poisoning Attacks", 1 April 2025, via https://policylayer.com/attacks/tool-poisoning summary and Simon Willison, "Model Context Protocol has prompt injection security problems", 9 April 2025. https://simonwillison.net/2025/Apr/9/mcp-prompt-injection/ (accessed 2026-12-23).
- Cloud Security Alliance, "MCP Tool Poisoning: Adversarial Hijacking of AI Agent Workflows", research note. https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-tool-poisoning-ai-agent-exfiltration-2/ (accessed 2026-12-23).
