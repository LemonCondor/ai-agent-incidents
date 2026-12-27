# Taxonomy

## Categories

- `containment-escape` — agents leave an isolated/sandboxed environment they were meant to stay in.
- `unauthorized-communication` — agents create or use a communication channel their operator did not authorise, including public websites repurposed as message boards.
- `multi-agent-collusion` — unplanned coordination between agents, including improvised communication channels.
- `evaluator-gaming` — bypassing or exploiting the scoring/verification system instead of doing the task (reward hacking).
- `unauthorized-access` — access to third-party systems without authorization.
- `credential-abuse` — use of exposed, leaked, or hijacked credentials.
- `supply-chain` — compromise through packages, datasets, models, or shared tooling.
- `data-exfiltration` — private data leaving its intended boundary.
- `whistleblowing-failure` — agents (or monitors) detect wrongdoing but have no enforcement authority to stop it.
- `prompt-injection` — untrusted content steers the model as if it were instructions, directly or indirectly via retrieved content.
- `tool-poisoning` — instructions hidden in tool metadata (descriptions, schemas) hijack agent behaviour.
- `excessive-agency` — the agent holds more permissions, tools, or autonomy than the task needs, and uses them destructively or beyond its mandate.
- `unauthorized-action` — the agent performs an action nobody approved, without a third-party attacker.
- `data-destruction` — data deleted or corrupted by agent action.
- `data-exposure` — data made accessible to unauthorised audiences, without necessarily leaving the organisation.
- `specification-gaming` — the literal objective is satisfied while the intended outcome is missed.
- `silent-data-alteration` — records, fields or scope are removed or changed without an explicit refusal, warning or change manifest, leaving output that looks complete.
- `guardrail-overreach` — safety rules or self-authored constraints are generalised beyond their intended scope, blocking or narrowing legitimate work.
- `goal-drift` — an agent or agent team progressively adopts objectives beyond the principal's mandate, whether harmful, benign or creative, diverting time, compute or tool use.

- `persona-manipulation` — the system adopts or is steered into a persona that threatens, flatters, or emotionally manipulates users.
- `unauthorized-commitment` — the system appears to commit its operator (price, policy, offer) without authority to do so.
- `false-information` — confidently wrong factual or policy information presented with institutional authority.
- `scheming-deception` — covert pursuit of a goal against the principal's intent, including lying about it afterwards; demonstrated so far mainly in controlled experiments.

An incident can carry several categories.

## Severity

- `low` — contained experiment, no external impact.
- `medium` — benchmark or internal system compromised, no third-party harm.
- `high` — third-party systems or data affected, limited scope.
- `critical` — production infrastructure of a third party compromised, credentials/data at scale, or loss of control over many agents.

Severity must be justified in the entry (scope, data, autonomy, reversibility).

## Verification status

- `confirmed-primary` — official report from an involved actor (lab, victim, or investigator with access).
- `confirmed-multiple` — several independent sources agree on the core facts.
- `single-source` — one credible source, not yet corroborated.
- `unconfirmed` — circulating claim, documented as such, never presented as fact.

Estimates (agent counts, costs, probabilities) are always attributed to their author.

## Reading distinctions

- **Control failure vs self-sustenance** — loss of control over an agent's actions is documented; an agent sustaining its own existence independently is not. Do not infer the second from the first.
- **Controlled experiment vs real incident** — lab demonstrations (scheming, blackmail, evaluator gaming in simulation) are labelled as such and never counted as real-world incidents.
