# Contributing to the AI Incident Observatory

This is a collaborative, public record of real AI agent incidents. Anyone can contribute. The observatory is only useful if every entry is trustworthy, so contributions follow strict sourcing rules and human review before merge.

## Three ways to contribute

### 1. Propose an incident (issue, easiest)
Open an issue with the **Incident proposal** form. Give the date, actors, category, and above all **primary source URLs**. A maintainer checks the sources; if the incident holds up, it becomes an entry (you can write it, or a maintainer will).

### 2. Submit an entry (pull request)
Fork the repo, copy `incidents/TEMPLATE.md` to `incidents/YYYY-MM-short-slug.md`, fill every field, add the incident to the README table, and open a PR. The PR template checklist must be completed.

### 3. Correct an existing entry
Open an issue with the **Correction** form, or a PR with the fix. Corrections must cite a source and are dated in the entry; git history is the audit trail. Factual corrections are as valuable as new incidents.

Translations (especially French), defense write-ups in `defenses/`, and taxonomy improvements are also welcome via PR.

## Non-negotiable rules

1. **Primary sources first.** Official reports from involved actors, then independent investigations with access, then reputable reporting. Exact URLs, publisher, date, access date. Social media posts and AI-generated summaries are not sources.
2. **No invented or inflated incidents.** No unsourced claims. Numbers are attributed to their author and labelled as estimates when they are estimates. If a claim is circulating but unverified, it is documented as `unconfirmed`, never as fact.
3. **Verification status is mandatory.** Every entry carries one of the statuses in [taxonomy.md](taxonomy.md): `confirmed-primary`, `confirmed-multiple`, `single-source`, `unconfirmed`.
4. **"What is not proven" is a required section.** State the popular claims the entry does *not* support. This is what separates this observatory from hype.
5. **No non-public exploit detail.** No credentials, no private data, no zero-day specifics beyond what sources already published. We document mechanisms at the level already made public.
6. **Human review before merge.** Nothing merges without maintainer review of sources and wording. Silence is not approval. AI-assisted drafting is allowed but must be disclosed in the PR, and the human submitter is responsible for every claim.
7. **Corrections are dated.** Fixes are noted in the entry with the correction date.

## Labels

- `incident-proposal` — a proposed new incident awaiting source check
- `needs-verification` — sources incomplete or conflicting
- `verified` — core facts confirmed against primary sources
- `correction` — fix to an existing entry
- `good-first-issue` — scoped, beginner-friendly contribution

## Code of conduct (summary)

Be precise, be civil, argue about evidence not people. No harassment, no spam, no self-promotion disguised as an incident, no posting of private data or credentials. Maintainers may close issues/PRs that violate sourcing rules without debate; repeated fabrication means a ban. Full text: Contributor Covenant principles apply.

## License

Content is CC BY 4.0. By contributing, you agree your contribution is published under the same license.
