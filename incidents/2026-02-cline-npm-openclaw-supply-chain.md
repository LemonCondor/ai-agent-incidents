---
id: 2026-02-cline-npm-openclaw-supply-chain
title: "Clinejection: prompt-injected triage agent leads to compromised Cline npm release"
date_start: 2026-01-28
date_end: 2026-02-17
disclosed: 2026-02-24
actors: [Cline, OpenClaw]
category: [prompt-injection, supply-chain, credential-abuse]
severity: high
verification_status: confirmed-multiple
sources:
  - https://incidentdatabase.ai/reports/7913/
---

# Clinejection: prompt-injected triage agent leads to compromised Cline npm release

## Summary

A crafted GitHub issue title injected Cline's AI triage workflow, which had shell access; via shared CI cache poisoning the attacker reached publishing credentials and on 17 February 2026 published cline@2.3.0, whose postinstall silently installed OpenClaw globally. About 4,000 downloads in roughly eight hours. Cline reported no user-data exfiltration and no malicious code beyond the unauthorised install.

Severity is **high**, justified by the scope and reversibility described below. Verification status: `confirmed-multiple`.

## Timeline

- **2026-01-28** — Incident or demonstration begins / is dated by sources.
- **2026-02-24** — Public disclosure or reporting used for this entry.

## Mechanism

Indirect injection into CI agent, cache trust-boundary crossing, stolen npm token.

## Proven impact

Unauthorised package published and installed an agent framework without consent.

## What is not proven

Data exfiltration or compromise of IDE extensions.

## Lessons

CI agents reading untrusted issues must have no shell and no path to release credentials or caches.

## Countermeasures

See [defenses/README.md](../defenses/README.md). Apply least privilege, confirmation outside the agent for irreversible or external actions, untrusted-content isolation, audit trails with visible diffs, and a stop control that interrupts execution.

## Sources

- https://incidentdatabase.ai/reports/7913/ — accessed 2026-12-27.
