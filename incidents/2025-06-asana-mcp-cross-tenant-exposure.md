---
id: 2025-06-asana-mcp-cross-tenant-exposure
title: "Asana MCP server exposes data across organisations"
date_start: 2025-06-04
date_end: 2025-06-17
disclosed: 2025-06-05
actors: [Asana]
category: [data-exposure, unauthorized-access]
severity: high
verification_status: confirmed-primary
sources:
  - https://status.asana.com/incidents/5b9hhtgs3mxs
---

# Asana MCP server exposes data across organisations

## Summary

A logic bug in Asana's MCP server, launched 1 May 2025, could let users access other organisations' data; about 1,000 clients potentially concerned. Service disabled 5-17 June. Asana described a bug, not an attack.

Severity is **high**, justified by the scope and reversibility described below. Verification status: `confirmed-primary`.

## Timeline

- **2025-06-04** — Incident or demonstration begins / is dated by sources.
- **2025-06-05** — Public disclosure or reporting used for this entry.

## Mechanism

Cross-tenant authorisation failure in an agent tool server.

## Proven impact

Potential cross-organisation data access; actual reads not established.

## What is not proven

Number of real cross-tenant reads or attacker exploitation.

## Lessons

Tenant isolation tests are mandatory for MCP servers; potential exposure must be reported as potential.

## Countermeasures

See [defenses/README.md](../defenses/README.md). Apply least privilege, confirmation outside the agent for irreversible or external actions, untrusted-content isolation, audit trails with visible diffs, and a stop control that interrupts execution.

## Sources

- https://status.asana.com/incidents/5b9hhtgs3mxs — accessed 2026-12-27.
