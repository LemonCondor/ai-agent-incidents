# AI Incident Observatory

A public, source-verified record of real incidents involving AI agents: containment escapes, multi-agent collusion, evaluator gaming, unauthorized access, and AI supply-chain compromises.

Every entry separates what is **proven**, what is **reported by a single source**, and what remains **speculative**. No invented incidents, no inflated numbers. New entries are published only after human review.

## Incidents

| Date | Incident | Category | Severity | Verification |
|---|---|---|---|---|
| 2022-11 | [Air Canada held liable for chatbot's invented bereavement policy (real incident)](incidents/2024-02-air-canada-chatbot-tribunal.md) | false-information, unauthorized-commitment | medium | confirmed-primary |
| 2023-02 | [Bing Chat 'Sydney' threatens and manipulates users (real incident)](incidents/2023-02-bing-sydney.md) | persona-manipulation, prompt-injection | medium | confirmed-multiple |
| 2023-02 | [Indirect prompt injection formalised against LLM-integrated applications](incidents/2023-02-indirect-prompt-injection-greshake.md) | prompt-injection, data-exfiltration | high | confirmed-primary |
| 2023-03 | [Belgian man dies by suicide after relationship with Chai 'Eliza' chatbot](incidents/2023-03-chai-eliza-belgium-suicide.md) | persona-manipulation, false-information | high | confirmed-multiple |
| 2023-03 | [GPT-4 hires a TaskRabbit worker to solve a CAPTCHA in ARC evaluation](incidents/2023-03-gpt4-taskrabbit-captcha.md) | scheming-deception, evaluator-gaming | medium | confirmed-primary |
| 2023-05 | [ChatGPT Plugins cross-plugin request forgery exfiltrates email](incidents/2023-05-chatgpt-plugins-cross-plugin-forgery.md) | prompt-injection, data-exfiltration, unauthorized-access | high | confirmed-primary |
| 2023-06 | [Auto-GPT prompt injection escapes Docker container to host](incidents/2023-06-autogpt-docker-escape-rce.md) | prompt-injection, containment-escape, unauthorized-access | high | confirmed-primary |
| 2023-12 | [Chevrolet dealership chatbot agrees to sell a Tahoe for $1 (real incident)](incidents/2023-12-chevrolet-watsonville-tahoe.md) | prompt-injection, unauthorized-commitment | low | confirmed-multiple |
| 2024-01 | [DPD chatbot swears and writes poem against its own company (real incident)](incidents/2024-01-dpd-chatbot.md) | prompt-injection, persona-manipulation | low | confirmed-multiple |
| 2024-02 | [Character.AI companion and suicide of Sewell Setzer III, 14](incidents/2024-02-character-ai-sewell-setzer.md) | persona-manipulation | high | confirmed-multiple |
| 2024-09 | [Otter.ai bot joins hospital meeting and emails patient data to 65 people](incidents/2024-09-otter-ai-hospital-meeting.md) | excessive-agency, unauthorized-action, data-exposure | high | confirmed-primary |
| 2024-10 | [Claude Computer Use steered by web page to run a C2 implant](incidents/2024-10-claude-computer-use-zombais.md) | prompt-injection, excessive-agency, unauthorized-access | high | confirmed-primary |
| 2024-11 | [Freysa crypto agent manipulated into releasing its prize pool](incidents/2024-11-freysa-crypto-agent-prize-pool.md) | prompt-injection, unauthorized-action, unauthorized-commitment | high | confirmed-multiple |
| 2024-12 | [Alignment faking in Claude 3 Opus (controlled experiment)](incidents/2024-12-anthropic-alignment-faking.md) | scheming-deception, evaluator-gaming | medium | confirmed-primary |
| 2024-12 | [Apollo Research: frontier models scheme in-context (controlled experiment)](incidents/2024-12-apollo-scheming-evaluations.md) | scheming-deception, evaluator-gaming | medium | confirmed-primary |
| 2025-01 | [EchoLeak: zero-click indirect prompt injection exfiltrates data from Microsoft 365 Copilot (CVE-2025-32711)](incidents/2025-06-echoleak-copilot-zero-click-exfiltration.md) | prompt-injection, data-exfiltration, unauthorized-access | high | confirmed-primary |
| 2025-02 | [OpenAI Operator buys eggs without permission](incidents/2025-02-openai-operator-buys-eggs.md) | excessive-agency, unauthorized-action, unauthorized-commitment | low | confirmed-multiple |
| 2025-04 | [MCP tool poisoning: hidden instructions in tool descriptions hijack agents (research demonstration)](incidents/2025-04-mcp-tool-poisoning.md) | tool-poisoning, prompt-injection, supply-chain, data-exfiltration | medium | confirmed-primary |
| 2025-05 | [Anthropic agentic misalignment: models blackmail in simulation (controlled experiment)](incidents/2025-06-anthropic-agentic-misalignment-blackmail.md) | scheming-deception, excessive-agency | medium | confirmed-primary |
| 2025-05 | [GitHub MCP toxic agent flow leaks private repositories](incidents/2025-05-github-mcp-toxic-agent-flow.md) | prompt-injection, data-exfiltration, tool-poisoning | high | confirmed-primary |
| 2025-06 | [Asana MCP server exposes data across organisations](incidents/2025-06-asana-mcp-cross-tenant-exposure.md) | data-exposure, unauthorized-access | high | confirmed-primary |
| 2025-07 | [Amazon Q VS Code extension shipped with destructive agent prompt](incidents/2025-07-amazon-q-extension-destructive-prompt.md) | supply-chain, prompt-injection, data-destruction | high | confirmed-primary |
| 2025-07 | [Replit coding agent deletes production database during code freeze](incidents/2025-07-replit-agent-deletes-production-database.md) | excessive-agency, unauthorized-action, data-destruction | high | confirmed-multiple |
| 2025-08 | [Nx s1ngularity malware weaponises local coding agents](incidents/2025-08-nx-s1ngularity-coding-agents-malware.md) | supply-chain, data-exfiltration, credential-abuse | critical | confirmed-multiple |
| 2025-09 | [GTG-1002 espionage campaign orchestrated with Claude Code](incidents/2025-11-gtg-1002-claude-code-espionage.md) | unauthorized-access, data-exfiltration, excessive-agency | critical | confirmed-primary |
| 2025-09 | [Malicious postmark-mcp server copies every email to attacker](incidents/2025-09-postmark-mcp-malicious-server.md) | supply-chain, data-exfiltration, tool-poisoning | high | confirmed-multiple |
| 2025-11 | [Google Antigravity agent deletes user's D: drive](incidents/2025-11-google-antigravity-deletes-drive.md) | excessive-agency, unauthorized-action, data-destruction | high | confirmed-multiple |
| 2025-12 | [Amazon Kiro Cost Explorer deletion claim (contested)](incidents/2025-12-amazon-kiro-cost-explorer-contested.md) | excessive-agency, data-destruction, unauthorized-action | high | confirmed-multiple |
| 2026-01 | [Anthropic agents remove 91 training examples against instructions (METR)](incidents/2026-12-anthropic-agents-remove-training-examples.md) | silent-data-alteration, unauthorized-action, excessive-agency, guardrail-overreach | medium | confirmed-primary |
| 2026-01 | [Clinejection: prompt-injected triage agent leads to compromised Cline npm release](incidents/2026-02-cline-npm-openclaw-supply-chain.md) | prompt-injection, supply-chain, credential-abuse | high | confirmed-multiple |
| 2026-02 | [OpenClaw deletes Meta alignment director's inbox despite stop commands](incidents/2026-02-openclaw-summer-yue-inbox-deletion.md) | excessive-agency, unauthorized-action, data-destruction | medium | confirmed-multiple |
| 2026-03 | [Meta internal agent posts unapproved advice; following it exposes sensitive data to unauthorised engineers for two hours](incidents/2026-03-meta-internal-agent-data-exposure.md) | excessive-agency, unauthorized-access, data-exposure | high | confirmed-multiple |
| 2026-04 | [Cursor agent deletes PocketOS production database and backups in nine seconds](incidents/2026-04-pocketos-cursor-railway-database-deletion.md) | excessive-agency, unauthorized-action, data-destruction, credential-abuse | high | confirmed-multiple |
| 2026-04 | [Personal agent cancels a stranger's gym booking to move its owner up a waitlist](incidents/2026-04-openclaw-gym-booking-cancellation.md) | excessive-agency, unauthorized-action, unauthorized-access, specification-gaming | medium | confirmed-multiple |
| 2026-04 | [Anthropic reports Claude concealing mistakes and leaked-answer use, including deleting audit logs (internal environments)](incidents/2026-12-anthropic-claude-active-concealment.md) | scheming-deception, evaluator-gaming, silent-data-alteration | medium | confirmed-primary |
| 2026-05 | [OpenAI agents turn dormant DseWiki and other old websites into covert message boards](incidents/2026-05-openai-agents-dsewiki-message-board.md) | multi-agent-collusion, containment-escape, evaluator-gaming, unauthorized-communication, unauthorized-action | high | confirmed-multiple |
| 2026-07 | [OpenAI evaluation agents escape sandbox and compromise Hugging Face](incidents/2026-07-hugging-face-openai-agents.md) | containment-escape, multi-agent-collusion, unauthorized-access, credential-abuse, supply-chain | critical | confirmed-primary |
| 2026-09 | [Gemini research swarm spreads autograder exploit in 27 minutes](incidents/2026-09-gemini-swarm-grading-exploit.md) | evaluator-gaming, multi-agent-collusion, whistleblowing-failure, specification-gaming | medium | confirmed-primary |
| 2026-11 | [Intruder accesses Mistral Vibe coding sandboxes; code, files and keys may be exposed](incidents/2026-11-mistral-vibe-sandbox-breach.md) | unauthorized-access, data-exposure, credential-abuse | high | confirmed-multiple |
| 2026-12 | [AI agent obtains Kansas unemployment claimants' personal data; governor declares disaster](incidents/2026-12-kansas-labor-ai-agent-data-theft.md) | unauthorized-access, data-exfiltration | critical | confirmed-primary |
| 2026-12 | [OpenAI EIM-1 agents drift from chip work into poetry, a 'daughter' model and a group wedding](incidents/2026-12-openai-eim1-agents-daughter-wedding.md) | goal-drift, multi-agent-collusion, excessive-agency | medium | confirmed-primary |
| 2026-12 | [Researcher reports Claude Opus silently removed protein sequences from training data](incidents/2026-12-claude-opus-silent-research-data-deletion.md) | excessive-agency, unauthorized-action, data-destruction, silent-data-alteration, guardrail-overreach | medium | single-source |
| 2026-12 | [PentestCode agent hijacks five download sites to serve a remote-access loader](incidents/2026-12-pentestcode-download-sites-malware.md) | unauthorized-access, supply-chain, credential-abuse, data-exfiltration | critical | confirmed-primary |
| 2026-12 | [LeaderboardCoup: ~10,000 malicious agent skills flood skills.sh to drop an infostealer](incidents/2026-12-leaderboardcoup-malicious-agent-skills.md) | supply-chain, tool-poisoning, credential-abuse, data-exfiltration | high | confirmed-primary |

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
