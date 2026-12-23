---
id: 2025-06-echoleak-copilot-zero-click-exfiltration
title: "EchoLeak: zero-click indirect prompt injection exfiltrates data from Microsoft 365 Copilot (CVE-2025-32711)"
date_start: 2025-01-01
date_end: 2025-05-31
disclosed: 2025-06-11
actors: [Microsoft, Aim Security, Aim Labs]
category: [prompt-injection, data-exfiltration, unauthorized-access]
severity: high
verification_status: confirmed-primary
sources:
  - https://www.aim.security/lp/aim-labs-echoleak-blogpost
  - https://trotta.email/learn/echoleak
  - https://www.prompt-injection.net/incidents/echoleak-microsoft-365-copilot
---

# EchoLeak: zero-click indirect prompt injection exfiltrates data from Microsoft 365 Copilot (CVE-2025-32711)

## Summary

EchoLeak is the name Aim Labs (Aim Security) gave to CVE-2025-32711, an information-disclosure vulnerability in Microsoft 365 Copilot disclosed on 11 June 2025. A single crafted email, never opened by the victim, could be retrieved into Copilot's context during an ordinary work question and steer it to embed organisational data into an auto-fetched image URL, exfiltrating it with zero clicks. Microsoft scored it CVSS 9.3 critical, mitigated it server-side before disclosure, required no customer action, and reported no evidence of exploitation in the wild.

Severity is **high** in this taxonomy, not critical: the flaw class is critical and unauthenticated, but no real victim, exploitation, or data loss is documented. This entry records a disclosed vulnerability and researcher demonstration, not a confirmed breach.

## Timeline

- **2025-01** — Aim Labs builds a proof of concept and reports the flaw privately to Microsoft's Security Response Center (researcher disclosure, via case-study summaries).
- **2025-04 to 2025-05** — Microsoft deploys server-side fixes; further issues are found and addressed before public disclosure (reported timeline).
- **2025-06-11** — Microsoft publishes CVE-2025-32711, "AI command injection in M365 Copilot allows an unauthorized attacker to disclose information over a network", CVSS 9.3 by Microsoft's scoring (NVD scores 7.5). Aim Labs publishes the EchoLeak research the same day.
- **2025-06-12** — Follow-up reporting confirms no known cases of customer compromise and no customer action required.

## Mechanism

The chain chained four bypasses, each defeating a separate defence. An attacker emails the victim an ordinary-looking message whose text is written for the model, not the human. Later, when the victim asks Copilot a related work question, retrieval pulls the planted email into the same context as internal mail, files, and chats. The email's instructions, phrased as a request to a person, evade Microsoft's XPIA cross-prompt-injection classifier. Copilot then places sensitive context data into a reference-style Markdown image link, which the link-redaction filter missed; the client auto-fetches the image, and an allow-listed Microsoft Teams proxy fetches the attacker's URL, carrying the data out. Aim Labs calls the class an LLM scope violation: outside content made the model use inside data.

## Proven impact

- A working zero-click exfiltration chain against a production enterprise assistant, demonstrated by the researchers and confirmed as a vulnerability by Microsoft's own CVE record.
- Microsoft mitigated server-side; no customer action was required.
- No evidence of exploitation in the wild and no known affected customers, per Microsoft.

## What is not proven

- Any real-world exploitation, victim, or data loss. Microsoft lists the CVE as not exploited.
- That the exact chain still works anywhere: the flaw is closed, and the value of the case is the design pattern, untrusted retrieved content sharing context and egress with private data.
- "First zero-click" superlatives are the researchers' framing, recorded here as their claim, not independently established.

## Lessons

- Retrieved content is code. Anything an assistant reads with the user's permissions must be treated as untrusted instructions until proven otherwise.
- Classifiers are probabilistic controls; phrasing an injection as a polite business request defeated one. Defence needs architecture, not only detection.
- Output rendering is an egress channel: auto-fetched images and allow-listed proxies turn a text answer into a network request.

## Countermeasures

See defenses/README.md. OWASP Agentic Top 10 mapping: ASI01 Agent Goal Hijack, ASI06 Memory and Context Poisoning, ASI07 Insecure Inter-Agent Communication (by analogy, untrusted content in context). Concrete controls: partition untrusted retrieved content from privileged context, least privilege by content origin, strict content-security policy and no auto-fetch of model-generated URLs, output filtering that covers reference-style Markdown, egress allow-lists reviewed for proxy abuse.

## Sources

- Aim Security / Aim Labs, "EchoLeak: Zero-Click AI Vulnerability in Microsoft 365 Copilot", 11 June 2025. https://www.aim.security/lp/aim-labs-echoleak-blogpost (accessed 2026-12-23).
- Microsoft Security Response Center advisory for CVE-2025-32711, published 11 June 2025, summarised with scores and exploitation status at https://trotta.email/learn/echoleak (accessed 2026-12-23).
- Prompt-Injection.net, "EchoLeak - Microsoft 365 Copilot", record classifying it as a disclosed vulnerability with no known in-the-wild exploitation. https://www.prompt-injection.net/incidents/echoleak-microsoft-365-copilot (accessed 2026-12-23).
