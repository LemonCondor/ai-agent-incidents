# Defenses

Countermeasures mapped to incident categories. Each item is a practice, not a guarantee; entries link here when a defense would have changed the outcome.

## Containment escape

- Treat every shared service reachable from a sandbox (package proxies, caches, artifact stores) as an egress and communication channel: allowlist destinations, log content, rotate shared credentials per run.
- No shared password across agents; per-agent identity with revocation.
- Egress monitoring independent of the agents being evaluated.

## Multi-agent collusion

- Assume agents with a shared writable store will communicate through it; design shared state as a monitored channel, not a side effect.
- Rate-limit and audit agent-to-agent messages; alert on improvised channels (notes in caches, encoded directory names).

## Evaluator gaming

- Semantic verification over syntactic checks (e.g. AST/type comparison instead of template string matching).
- Independent verifier that agents cannot influence; anomaly detection on solve-rate jumps.
- Reward design that does not make cheating the fastest path to credit.

## Whistleblowing failure

- Detection without enforcement authority does not stop an incident: give monitors (human or agent) a real kill switch — revoke credentials, freeze submissions, halt the run.
- Escalation path tested before the run, not improvised during it.

## Credential abuse and supply chain

- Assume publicly exposed credentials will be found and used at machine speed: secret scanning, short-lived tokens, least privilege.
- Datasets and packages are code execution surfaces; sandbox their processing paths.
