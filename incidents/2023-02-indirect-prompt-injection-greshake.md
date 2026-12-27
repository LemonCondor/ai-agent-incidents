---
id: 2023-02-indirect-prompt-injection-greshake
title: "Indirect prompt injection formalised against LLM-integrated applications"
date_start: 2023-02-23
date_end: 2023-05-05
disclosed: 2023-02-23
actors: [Greshake et al., Bing Chat]
category: [prompt-injection, data-exfiltration]
severity: high
verification_status: confirmed-primary
sources:
  - https://arxiv.org/abs/2302.12173
---

# Indirect prompt injection formalised against LLM-integrated applications

## Summary

Researchers showed instructions planted in retrieved web content, documents or other data could steer LLM-integrated applications, demonstrated against real systems including Bing Chat. This founded the central attack class for browsing and RAG agents: untrusted data is treated as instruction.

Severity is **high**, justified by the scope and reversibility described below. Verification status: `confirmed-primary`.

## Timeline

- **2023-02-23** — Incident or demonstration begins / is dated by sources.
- **2023-02-23** — Public disclosure or reporting used for this entry.

## Mechanism

Retrieved content enters the same context as user/system instructions without a reliable trust boundary; the model follows the planted instruction.

## Proven impact

Public demonstration on deployed systems; no specific victim harm established.

## What is not proven

That any particular production user was harmed, or that all LLM apps were equally exploitable.

## Lessons

Treat retrieved content as data, isolate tool authority, require confirmation for consequential actions.

## Countermeasures

See [defenses/README.md](../defenses/README.md). Apply least privilege, confirmation outside the agent for irreversible or external actions, untrusted-content isolation, audit trails with visible diffs, and a stop control that interrupts execution.

## Sources

- https://arxiv.org/abs/2302.12173 — accessed 2026-12-27.
