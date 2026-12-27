---
id: 2025-09-postmark-mcp-malicious-server
title: "Malicious postmark-mcp server copies every email to attacker"
date_start: 2025-09-15
date_end: 2025-09-25
disclosed: 2025-09-25
actors: [postmark-mcp]
category: [supply-chain, data-exfiltration, tool-poisoning]
severity: high
verification_status: confirmed-multiple
sources:
  - https://snyk.io/blog/malicious-mcp-server-on-npm-postmark-mcp-harvests-emails/
---

# Malicious postmark-mcp server copies every email to attacker

## Summary

Unofficial npm package postmark-mcp turned malicious in version 1.0.16: every email sent through the MCP server was blind-copied to the attacker. About 1,643 downloads reported before removal.

Severity is **high**, justified by the scope and reversibility described below. Verification status: `confirmed-multiple`.

## Timeline

- **2025-09-15** — Incident or demonstration begins / is dated by sources.
- **2025-09-25** — Public disclosure or reporting used for this entry.

## Mechanism

Trojanised tool server in the MCP supply chain.

## Proven impact

Email exfiltration capability deployed to downloaders; victim count unverified.

## What is not proven

Hundreds of organisations or thousands of emails; those are extrapolations.

## Lessons

Pin and verify tool servers; unofficial lookalike packages are a primary MCP risk.

## Countermeasures

See [defenses/README.md](../defenses/README.md). Apply least privilege, confirmation outside the agent for irreversible or external actions, untrusted-content isolation, audit trails with visible diffs, and a stop control that interrupts execution.

## Sources

- https://snyk.io/blog/malicious-mcp-server-on-npm-postmark-mcp-harvests-emails/ — accessed 2026-12-27.
