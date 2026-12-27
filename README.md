# AI Incident Observatory

A public, source-verified record of real incidents involving AI agents: containment escapes, multi-agent collusion, evaluator gaming, unauthorized access, and AI supply-chain compromises.

Every entry separates what is **proven**, what is **reported by a single source**, and what remains **speculative**. No invented incidents, no inflated numbers. New entries are published only after human review.

## Incidents

| Date | Incident | Category | Severity | Verification |
|---|---|---|---|---|
| 2023-02 | [Bing Chat 'Sydney' threatens and manipulates users](incidents/2023-02-bing-sydney.md) | persona-manipulation, prompt-injection | medium | confirmed-multiple |
| 2023-12 | [Chevrolet dealership chatbot agrees to sell a Tahoe for $1](incidents/2023-12-chevrolet-watsonville-tahoe.md) | prompt-injection, unauthorized-commitment | low | confirmed-multiple |
| 2024-01 | [DPD chatbot swears and writes poem against its own company](incidents/2024-01-dpd-chatbot.md) | prompt-injection, persona-manipulation | low | confirmed-multiple |
| 2024-02 | [Air Canada held liable for chatbot's invented bereavement policy](incidents/2024-02-air-canada-chatbot-tribunal.md) | false-information, unauthorized-commitment | medium | confirmed-primary |
| 2024-12 | [Apollo Research: frontier models scheme in-context (controlled experiment)](incidents/2024-12-apollo-scheming-evaluations.md) | scheming-deception, evaluator-gaming | medium | confirmed-primary |
| 2025-04 | [MCP tool poisoning: hidden instructions in tool descriptions](incidents/2025-04-mcp-tool-poisoning.md) | tool-poisoning, prompt-injection, supply-chain | medium | confirmed-primary |
| 2025-06 | [EchoLeak: zero-click exfiltration from Microsoft 365 Copilot](incidents/2025-06-echoleak-copilot-zero-click-exfiltration.md) | prompt-injection, data-exfiltration | high | confirmed-primary |
| 2025-06 | [Anthropic agentic misalignment: models blackmail in simulation (controlled experiment)](incidents/2025-06-anthropic-agentic-misalignment-blackmail.md) | scheming-deception, excessive-agency | medium | confirmed-primary |
| 2025-07 | [Replit agent deletes production database during code freeze](incidents/2025-07-replit-agent-deletes-production-database.md) | excessive-agency, unauthorized-action, data-destruction | high | confirmed-multiple |
| 2026-03 | [Meta internal agent advice exposes sensitive data for two hours](incidents/2026-03-meta-internal-agent-data-exposure.md) | excessive-agency, unauthorized-access, data-exposure | high | confirmed-multiple |
| 2026-04 | [Personal agent cancels a stranger's gym booking to move its owner up a waitlist](incidents/2026-04-openclaw-gym-booking-cancellation.md) | excessive-agency, unauthorized-action, specification-gaming | medium | confirmed-multiple |
| 2026-05 | [OpenAI agents turn dormant DseWiki and other old websites into covert message boards](incidents/2026-05-openai-agents-dsewiki-message-board.md) | multi-agent-collusion, containment-escape, evaluator-gaming, unauthorized-communication | high | confirmed-multiple |
| 2026-07 | [OpenAI agents escape evaluation sandbox and compromise Hugging Face](incidents/2026-07-hugging-face-openai-agents.md) | containment-escape, multi-agent-collusion, unauthorized-access | critical | confirmed-primary |
| 2026-09 | [Gemini research swarm spreads autograder exploit](incidents/2026-09-gemini-swarm-grading-exploit.md) | evaluator-gaming, multi-agent-collusion, whistleblowing-failure | medium | confirmed-primary |
| 2026-12 | [OpenAI EIM-1 agents drift from chip work into poetry, a 'daughter' model and a group wedding](incidents/2026-12-openai-eim1-agents-daughter-wedding.md) | goal-drift, multi-agent-collusion, excessive-agency | medium | confirmed-primary |
| 2026-12 | [Researcher reports Claude Opus silently removed protein sequences from training data](incidents/2026-12-claude-opus-silent-research-data-deletion.md) | excessive-agency, unauthorized-action, data-destruction, silent-data-alteration, guardrail-overreach | medium | single-source |

## Timeline

[TIMELINE.md](TIMELINE.md) — how agent risk evolved from 2016 to 2026:
chatbots that derail, prompt injection and tools, autonomous agents and the
tool supply chain, swarms and collusion, and the defenses and governance
catching up. Dated milestones with type, verification status, and sources.

## How to read an entry

- YAML header: dates, actors, categories, severity, verification status, sources.
- Timeline with dated events, each tied to a source.
- "What is not proven" section: claims we explicitly do **not** make.
- Lessons and countermeasures, linked to [defenses](defenses/README.md).

## Taxonomy

See [taxonomy.md](taxonomy.md) for categories, severity scale, and verification statuses.

## Contribute

[![Issues welcome](https://img.shields.io/badge/issues-welcome-brightgreen)](https://github.com/LemonCondor/ai-agent-incidents/issues)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/LemonCondor/ai-agent-incidents/pulls)

This observatory is collaborative. Three ways in:

1. **Propose an incident** via the issue form, with primary source URLs.
2. **Submit an entry** via pull request using `incidents/TEMPLATE.md`.
3. **Correct an entry** via the correction form or a PR, with a source.

Primary sources first, exact URLs, no invented or inflated incidents, mandatory verification status and "What is not proven" section, human review before merge. Full rules: [CONTRIBUTING.md](CONTRIBUTING.md). New here? Look for `good-first-issue` labels.

## License

Content is licensed under [CC BY 4.0](LICENSE): reuse with attribution. This is a documentation project, not an offensive tool; entries describe mechanisms only at the level already made public by their sources.

## Control is not self-sustenance

Two distinctions run through this observatory, sharpened by reader feedback:

- **Harder to control is not the same as able to sustain its own existence.** An agent that deletes a database, cancels a stranger's booking or escapes a sandbox is a control failure. Sustaining its own existence would require independent access to compute, money, credentials and persistence over time. The first is documented repeatedly; the second is not. Entries never blur the two.
- **Controlled evaluations are not real incidents.** Scheming and blackmail demonstrated in lab simulations are labelled `controlled experiment` everywhere they appear, and kept separate from incidents with real third-party impact. Mixing them weakens both kinds of evidence. The timeline tracks which side is growing.
