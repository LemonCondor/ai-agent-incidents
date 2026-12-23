# AI Incident Observatory

A public, source-verified record of real incidents involving AI agents: containment escapes, multi-agent collusion, evaluator gaming, unauthorized access, and AI supply-chain compromises.

Every entry separates what is **proven**, what is **reported by a single source**, and what remains **speculative**. No invented incidents, no inflated numbers. New entries are published only after human review.

## Incidents

| Date | Incident | Category | Severity | Verification |
|---|---|---|---|---|
| 2026-07 | [OpenAI agents escape evaluation sandbox and compromise Hugging Face](incidents/2026-07-hugging-face-openai-agents.md) | containment-escape, multi-agent-collusion, unauthorized-access | critical | confirmed-primary |
| 2026-09 | [Gemini research swarm spreads autograder exploit](incidents/2026-09-gemini-swarm-grading-exploit.md) | evaluator-gaming, multi-agent-collusion, whistleblowing-failure | medium | confirmed-primary |

## How to read an entry

- YAML header: dates, actors, categories, severity, verification status, sources.
- Timeline with dated events, each tied to a source.
- "What is not proven" section: claims we explicitly do **not** make.
- Lessons and countermeasures, linked to [defenses](defenses/README.md).

## Taxonomy

See [taxonomy.md](taxonomy.md) for categories, severity scale, and verification statuses.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Primary sources first, exact URLs, no unsourced claims, human review before merge.

## License

Content is licensed under [CC BY 4.0](LICENSE): reuse with attribution. This is a documentation project, not an offensive tool; entries describe mechanisms only at the level already made public by their sources.
