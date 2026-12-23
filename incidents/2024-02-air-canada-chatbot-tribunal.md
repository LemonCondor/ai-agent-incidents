---
id: 2024-02-air-canada-chatbot-tribunal
title: "Air Canada held liable for chatbot's invented bereavement policy (real incident)"
date_start: 2022-11-11
date_end: 2024-02-14
disclosed: 2024-02-14
actors: [Air Canada, Jake Moffatt, BC Civil Resolution Tribunal]
category: [false-information, unauthorized-commitment]
severity: medium
verification_status: confirmed-primary
sources:
  - https://www.law360.ca/ca/articles/1804075/court-rejects-air-canada-s-remarkable-denial-of-liability-regarding-misinformation-by-its-chatbot
  - https://en.wikipedia.org/wiki/Moffatt_v._Air_Canada
---

# Air Canada held liable for chatbot's invented bereavement policy (real incident)

## Summary

In November 2022, Jake Moffatt asked Air Canada's website chatbot about bereavement fares after his grandmother's death. The chatbot said he could book at full price and claim the reduced rate retroactively within 90 days. The real policy barred retroactive claims. Relying on the chatbot, he booked; Air Canada refused the refund. On 14 February 2024, British Columbia's Civil Resolution Tribunal (Moffatt v. Air Canada, 2024 BCCRT 149) found negligent misrepresentation, rejected the argument that the airline was not liable for its chatbot — "in effect, Air Canada suggests the chatbot is a separate legal entity" — and ordered payment of CA$812.02 including damages, interest, and fees.

Severity is **medium**: small money, large precedent — a company is responsible for what its chatbot tells customers.

## Timeline

- **2022-11-11** — Moffatt's grandmother dies in Ontario; the same day he asks the website chatbot about bereavement fares and is told retroactive application within 90 days is possible. A phone representative quotes about CA$380 each way.
- **2022-11-12 / 2022-11-18** — Flights Vancouver–Toronto and return, booked at full price (CA$794.98 and CA$845.38 as listed in the decision).
- **2022-11-17** — Moffatt applies for the bereavement rate within the chatbot's stated window; Air Canada refuses, citing the actual policy.
- **2024-02-14** — Tribunal decision 2024 BCCRT 149: negligent misrepresentation; CA$650.88 damages + CA$36.14 interest + CA$125 fees = CA$812.02, payable within 14 days. "It makes no difference whether the information comes from a static page or a chatbot."

## Mechanism

The chatbot generated a plausible but false policy procedure, contradicting the airline's own policy page. No attacker and no prompt injection: ordinary customer, ordinary question, hallucinated answer presented with institutional authority and no verification path.

## Proven impact

- Customer relied on false information and paid more than the bereavement fare.
- Tribunal held the company liable for chatbot output; the decision is a small-claims ruling binding the parties, widely cited as persuasive precedent.

## What is not proven

- The chatbot's model, vendor, or retrieval setup: Air Canada told the tribunal nothing about the system, and the decision does not need it.
- That this binds other courts or jurisdictions: it does not; its force is persuasive.
- How many other customers received the same wrong answer: not in the record.

## Lessons

- "The chatbot said it" is the company saying it, legally and reputationally.
- Policy answers must be grounded in the authoritative policy text, with the source shown, or refused.
- A disclaimer does not transfer liability for negligent misrepresentation.

## Countermeasures

See defenses/README.md. Controls: retrieval-grounded answers over versioned policy documents with citations, refusal/escalation when grounding is weak, contradiction checks against published policy, logging of customer-facing answers for dispute evidence, human review of high-stakes categories (refunds, bereavement, medical).

## Sources

- Law360 Canada, "Court rejects Air Canada's 'remarkable' denial of liability regarding misinformation by its chatbot", 2024-02-16. https://www.law360.ca/ca/articles/1804075/court-rejects-air-canada-s-remarkable-denial-of-liability-regarding-misinformation-by-its-chatbot (accessed 2026-12-23).
- Wikipedia, "Moffatt v. Air Canada", summarising 2024 BCCRT 149. https://en.wikipedia.org/wiki/Moffatt_v._Air_Canada (accessed 2026-12-23).
- Primary source: Civil Resolution Tribunal of British Columbia, Moffatt v. Air Canada, 2024 BCCRT 149, decided 2024-02-14.
