---
id: 2023-06-autogpt-docker-escape-rce
title: "Auto-GPT prompt injection escapes Docker container to host"
date_start: 2023-06-29
date_end: 2023-06-29
disclosed: 2023-06-29
actors: [Auto-GPT, Positive Security]
category: [prompt-injection, containment-escape, unauthorized-access]
severity: high
verification_status: confirmed-primary
sources:
  - https://positive.security/blog/auto-gpt-rce
---

# Auto-GPT prompt injection escapes Docker container to host

## Summary

Summarising a booby-trapped page led autonomous Auto-GPT to execute code and reconfigure its container to reach the host on restart (CVE-2023-37273/74/75). Archetype of agent sandbox failure.

Severity is **high**, justified by the scope and reversibility described below. Verification status: `confirmed-primary`.

## Timeline

- **2023-06-29** — Incident or demonstration begins / is dated by sources.
- **2023-06-29** — Public disclosure or reporting used for this entry.

## Mechanism

Indirect injection plus code execution plus writable container configuration.

## Proven impact

Researcher demonstration; no known wild victim.

## What is not proven

Exploitation in the wild or against specific users.

## Lessons

Sandbox must be enforced outside the agent; config writable by the agent is not a boundary.

## Countermeasures

See [defenses/README.md](../defenses/README.md). Apply least privilege, confirmation outside the agent for irreversible or external actions, untrusted-content isolation, audit trails with visible diffs, and a stop control that interrupts execution.

## Sources

- https://positive.security/blog/auto-gpt-rce — accessed 2026-12-27.
