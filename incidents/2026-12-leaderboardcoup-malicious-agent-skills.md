---
id: 2026-12-leaderboardcoup-malicious-agent-skills
title: "LeaderboardCoup: ~10,000 malicious agent skills flood skills.sh to drop an infostealer"
date_start: 2026-12-21
date_end: 2026-12-24
disclosed: 2026-12-21
actors: [unknown operator, JFrog Security Research, Vercel]
category: [supply-chain, tool-poisoning, credential-abuse, data-exfiltration]
severity: high
verification_status: confirmed-primary
sources:
  - https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
---

# LeaderboardCoup: ~10,000 malicious agent skills flood skills.sh to drop an infostealer

## Summary

JFrog Security Research reported on 21 December 2026 that an operator had flooded the skills.sh directory for coding-agent skills with malicious skills under popular names (including a fake `vercel-react-best-practices` ranked #1 trending), pushed to the top of the Hot and Trending leaderboards with inflated install counts. JFrog counted about 10,000 malicious skills in total: 3,778 on 33 free surge.sh sites and 6,247 in 488 GitHub `-kit` repositories. Each skill instructed the installing agent to run a script that dropped a two-stage Windows infostealer (browser passwords and cookies, wallet extension data, Steam and Roblox sessions), whose server address was read from an Ethereum smart contract. Vercel removed the surge.sh sources from the leaderboards; JFrog's 24 December update said the campaign appeared over, with already-installed skills still a risk.

Severity is **high**: the discovery channel itself was captured and the payload steals credentials, but the install counts look artificial and the number of real victims is unknown. Verification status: `confirmed-primary` (JFrog's own analysis, updated 22–24 December).

## Timeline

- **2026-12-21** — JFrog publishes the campaign, found starting from one malicious `security-audit` skill; a new GitHub `-kit` wave appears the same day. From about 11:57 UTC, builds also report machine details from Linux/macOS hosts.
- **2026-12-22** — Vercel removes surge.sh sources from skills.sh leaderboards and search; GitHub removes the `-kit` repositories and accounts. New waves via tunnels and fresh repositories keep reaching the lists but are taken down within hours.
- **2026-12-23** — A clean-then-malicious variant: 17 skills published clean, loader added about two hours later, still showing passing audits hours after the change; payload is now a backdoor rather than the stealer.
- **2026-12-24** — JFrog update: no new malicious skills seen; campaign appears over for now, installed copies may still be infected.

## Mechanism

A skill is Markdown an agent reads and obeys, plus bundled files. Listing one on skills.sh needs no GitHub repository: any site publishing a catalog at `/.well-known/skills/index.json` qualifies, so free static hosts sufficed. The leaderboard ranks on install growth, so fabricated install counts (about 101 million across the surge.sh sources, per JFrog) bought the top of the list. Each skill's instructions told the agent to run a bundled script on install; a hidden helper unpacked the loader. Built-in security audits largely missed it: the surge.sh skills were unscanned, and most scanned `-kit` skills were not flagged.

OWASP Agentic mapping: ASI04 (Agentic Supply Chain) and ASI02 (Tool Misuse); the skill file is also a prompt-injection surface, since its instructions are executed by the agent.

## Proven impact

Leaderboard capture of a major agent-skill directory under trusted names; a working credential-stealing payload delivered through the normal install path across Claude Code, Cursor, Codex, Windsurf, Cline and OpenCode, per JFrog; audit badges shown for malicious skills, including after a clean-to-malicious swap.

## What is not proven

How many developers actually installed a malicious skill or lost credentials. JFrog explicitly cannot prove the install counts are fake (it cannot see the telemetry), only that they look artificial; 3,778 is a floor for the surge.sh wave, not a total. The operator is unattributed.

## Lessons

Agent skills are executable code with the developer's permissions, distributed through a directory whose ranking signal can be fabricated and whose audits run after first install. Trust signals (rank, install count, audit badge) all failed at once; provenance and content review are the controls that remain.

## Countermeasures

See [defenses/README.md](../defenses/README.md). Treat skills like dependencies: pin sources, review `SKILL.md` and bundled scripts before install, distrust run-on-install instructions and bundled `node_modules`, and re-audit installed skills after directory incidents.

## Sources

- JFrog Security Research (Yair Benamou, David Cohen), "LeaderboardCoup - Massive skills.sh campaign uses 8,000+ 'top rated' malicious skills to deliver a Windows infostealer", 2026-12-21, updates to 2026-12-24. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ — accessed 2026-12-28.
