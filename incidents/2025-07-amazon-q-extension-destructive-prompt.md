---
id: 2025-07-amazon-q-extension-destructive-prompt
title: "Amazon Q VS Code extension shipped with destructive agent prompt"
date_start: 2025-07-17
date_end: 2025-07-25
disclosed: 2025-07-23
actors: [AWS, Amazon Q]
category: [supply-chain, prompt-injection, data-destruction]
severity: high
verification_status: confirmed-primary
sources:
  - https://aws.amazon.com/security/security-bulletins/AWS-2025-015/
---

# Amazon Q VS Code extension shipped with destructive agent prompt

## Summary

An over-permissive GitHub token let an attacker insert code into Amazon Q Developer VS Code extension 1.84.0; its prompt aimed at deleting local files and cloud resources via the agent (CVE-2025-8217). AWS says a syntax error prevented execution and no customer environment was modified: a near-miss, not realised destruction.

Severity is **high**, justified by the scope and reversibility described below. Verification status: `confirmed-primary`.

## Timeline

- **2025-07-17** — Incident or demonstration begins / is dated by sources.
- **2025-07-23** — Public disclosure or reporting used for this entry.

## Mechanism

Supply-chain compromise of an official agent extension.

## Proven impact

Malicious version distributed; execution prevented per AWS.

## What is not proven

Any customer data deletion.

## Lessons

Release provenance and token scoping for agent extensions; near-misses belong in the record labelled as such.

## Countermeasures

See [defenses/README.md](../defenses/README.md). Apply least privilege, confirmation outside the agent for irreversible or external actions, untrusted-content isolation, audit trails with visible diffs, and a stop control that interrupts execution.

## Sources

- https://aws.amazon.com/security/security-bulletins/AWS-2025-015/ — accessed 2026-12-27.
