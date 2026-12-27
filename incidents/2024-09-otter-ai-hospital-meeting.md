---
id: 2024-09-otter-ai-hospital-meeting
title: "Otter.ai bot joins hospital meeting and emails patient data to 65 people"
date_start: 2024-09-23
date_end: 2025-10-27
disclosed: 2025-10-27
actors: [Otter.ai, Ontario hospital]
category: [excessive-agency, unauthorized-action, data-exposure]
severity: high
verification_status: confirmed-primary
sources:
  - https://www.ipc.on.ca/en/media/5995/download
  - https://www.aiaaic.org/aiaaic-repository/ai-algorithmic-and-automation-incidents/otter-ai-bot-leaks-hospital-patient-health-information
---

# Otter.ai bot joins hospital meeting and emails patient data to 65 people

## Summary

A former physician's Otter.ai auto-join bot entered a hepatology meeting uninvited by attendees, transcribed health information about seven patients and emailed the summary to 65 invitees, including 12 no longer employed. Ontario IPC published its response in October 2025.

Severity is **high**, justified by the scope and reversibility described below. Verification status: `confirmed-primary`.

## Timeline

- **2024-09-23** — Incident or demonstration begins / is dated by sources.
- **2025-10-27** — Public disclosure or reporting used for this entry.

## Mechanism

Calendar delegation with stale identity, auto-join and auto-share without live host authorisation.

## Proven impact

Sensitive patient information distributed beyond the care team; regulatory investigation.

## What is not proven

That recipients misused the data, or exact downstream harm.

## Lessons

Offboarding must revoke agent delegations; auto-join/auto-share need host confirmation and recipient checks.

## Countermeasures

See [defenses/README.md](../defenses/README.md). Apply least privilege, confirmation outside the agent for irreversible or external actions, untrusted-content isolation, audit trails with visible diffs, and a stop control that interrupts execution.

## Sources

- https://www.ipc.on.ca/en/media/5995/download — accessed 2026-12-27.
- https://www.aiaaic.org/aiaaic-repository/ai-algorithmic-and-automation-incidents/otter-ai-bot-leaks-hospital-patient-health-information — accessed 2026-12-27.
