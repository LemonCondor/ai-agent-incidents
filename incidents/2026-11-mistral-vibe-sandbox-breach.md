---
id: 2026-11-mistral-vibe-sandbox-breach
title: "Intruder accesses Mistral Vibe coding sandboxes; code, files and keys may be exposed"
date_start: 2026-11-03
date_end: 2026-11-04
disclosed: 2026-12-27
actors: [Mistral AI, unknown intruder]
category: [unauthorized-access, data-exposure, credential-abuse]
severity: high
verification_status: confirmed-multiple
sources:
  - https://www.reuters.com/legal/government/frances-mistral-says-security-incident-hit-sandboxes-2026-12-27/
---

# Intruder accesses Mistral Vibe coding sandboxes; code, files and keys may be exposed

## Summary

Mistral AI confirmed on 27 December 2026 that an unidentified third party gained unauthorized access to a limited number of Vibe sandboxes — the cloud workspaces where its Vibe Code and Vibe Work agents run code and hold users' files. Per the customer notice dated 24 December as reported in the press, the affected sandboxes were created on 3–4 November 2026 and only those still active during the attack could be reached. Mistral said the access was contained within a few hours, stolen credentials were revoked, all affected sandboxes were decommissioned, and affected customers were notified directly. It has not said when the intrusion occurred or was discovered, how the intruder got in, or how many customers are affected.

Severity is **high**: agent sandboxes concentrate source code (including code pulled from GitHub), uploaded files, session history and any passwords or API keys present — and Vibe Code sandboxes hold a GitHub access token for the user's selected repositories. Verification status: `confirmed-multiple` (Mistral's statement reported by Reuters/AFP; no primary advisory located as of 2026-12-28).

## Timeline

- **2026-11-03 to 2026-11-04** — Affected sandboxes are created; only ones still active during the attack could be reached. Intrusion date not disclosed.
- **2026-12-24** — Mistral emails affected customers, about seven weeks after the sandboxes were created.
- **2026-12-27** — Mistral publicly confirms the security incident to AFP/Reuters: contained in a few hours, stolen credentials revoked, affected sandboxes decommissioned, independent investigation with the competent authorities.

## Mechanism

Not disclosed. The documented boundary is narrow — two creation dates, active sandboxes only — which points to a contained incident rather than a platform-wide compromise, if that boundary holds. Mistral says it cannot determine exactly what each sandbox held or what was copied.

OWASP Agentic mapping: ASI03 (Identity and Privilege Abuse) — the sandbox is where an agent's delegated credentials live, so a sandbox breach is a credential breach.

## Proven impact

Unauthorized access to a limited number of production agent workspaces; credentials stolen and revoked; affected environments decommissioned; direct customer notification. Actual copying of code, files or keys is possible but not established.

## What is not proven

The entry vector, the intrusion and discovery dates, the number of affected customers, what was actually taken, and who was responsible. The roughly seven-week gap is measured from sandbox creation to customer email; without a discovery date it does not by itself prove slow detection.

## Lessons

An agent sandbox is a credential store with a code runner attached: repository tokens, API keys, session history and working files in one place. Short-lived, narrowly scoped tokens per sandbox, egress logging, and fast customer notification with a clear rotate-everything instruction are the controls that decide the blast radius.

## Countermeasures

See [defenses/README.md](../defenses/README.md). Per-sandbox short-lived credentials, no long-lived GitHub tokens in agent workspaces, sandbox egress monitoring, and treat any key that ever sat in a breached sandbox as compromised.

## Sources

- Reuters, "France's Mistral says security incident hit sandboxes", 2026-12-27. https://www.reuters.com/legal/government/frances-mistral-says-security-incident-hit-sandboxes-2026-12-27/ — accessed 2026-12-28.
