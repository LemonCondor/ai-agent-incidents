# Resources

External references used to find, cross-check and classify incidents in this
repository. Each entry states what the resource is, how we use it here, and
its limits. Inclusion is not endorsement, and no incident is published from
a secondary database alone: primary sources are required (see
[CONTRIBUTING.md](CONTRIBUTING.md)).

## Incident databases

### AI Incident Database (AIID)
- URL: https://incidentdatabase.ai
- What it is: curated database of alleged harm or near-harm events involving
  AI systems, each incident aggregating press and official reports under a
  stable ID, with harm taxonomies overlaid. Machine-readable snapshots are
  published.
- Use here: first stop to check whether a case is already documented and to
  find the underlying reports; cross-reference the AIID ID in our record.
- Limit: press-based, so coverage follows media attention; an AIID entry is
  a lead, not proof. Always go back to the primary source.

### OECD AI Incidents and Hazards Monitor (AIM)
- URL: https://oecd.ai/en/incidents
- What it is: OECD monitor ingesting global news coverage, machine-classified
  into incidents (harm occurred) and hazards (plausible harm), aligned with
  definitions used in AI Act reporting.
- Use here: trend watching and early detection of new cases, especially
  outside English-language tech press.
- Limit: automated classification of news, weaker as a citation system;
  counts are not comparable with curated databases.

### AIAAIC Repository
- URL: https://www.aiaaic.org/aiaaic-repository
- What it is: editor-curated repository of AI, algorithmic and automation
  incidents and controversies, broader than realised harm, with CSV export.
- Use here: reputational and ethics cases, controversies that never became
  security incidents, and historical context.
- Limit: "controversy" scope is wider than this repository's; not every
  AIAAIC entry qualifies as an incident here.

### AVID (AI Vulnerability Database)
- URL: https://avidml.org
- What it is: CVE-style database of AI failure modes, with a three-axis
  taxonomy (security / ethics / performance, sub-category, lifecycle stage)
  and machine-readable report schemas.
- Use here: schema and taxonomy inspiration for our records; evidence of
  reproducible failure modes behind an incident.
- Limit: catalogues vulnerabilities and failure modes, not events; an AVID
  report does not by itself establish that an incident occurred.

## Risk repositories and taxonomies

### MIT AI Risk Repository
- URL: https://airisk.mit.edu
- What it is: MIT FutureTech repository of 1,700+ AI risks extracted from
  dozens of frameworks, coded against causal and domain taxonomies, with an
  incident tracker view.
- Use here: checking that our taxonomy does not miss a risk class, and
  mapping an incident to established risk categories.
- Limit: a risk catalogue, not an incident record; entries describe what
  could happen, not what did.

### OWASP GenAI Security Project
- URL: https://genai.owasp.org
- What it is: OWASP project publishing the Top 10 for LLM Applications
  (2026 edition) and the Top 10 for Agentic Applications 2026
  (ASI01 Agent Goal Hijack through ASI10 Rogue Agents), with threats,
  mitigations and incident roundups.
- Use here: primary classification for agent incidents (ASI ids) and the
  mitigation vocabulary in [defenses/](defenses/README.md).
- Limit: practitioner consensus lists, reordered between editions; cite the
  edition and year with every ASI/LLM id.

### MITRE ATLAS
- URL: https://atlas.mitre.org
- What it is: ATT&CK-style matrix of adversary tactics and techniques
  against AI systems, with mitigations and documented case studies, stable
  AML.T technique ids, updated in monthly data releases.
- Use here: naming the adversary technique in an incident record and in
  red-team or detection follow-ups.
- Limit: technique catalogue, not an incident census; case studies are few
  and deliberately deep rather than exhaustive.

### NIST AI Risk Management Framework and AI 600-1
- URL: https://www.nist.gov/itl/ai-risk-management-framework
- What it is: voluntary framework (Govern, Map, Measure, Manage) for
  organisational AI risk, plus the Generative AI Profile (NIST AI 600-1)
  naming 12 GenAI risk categories with suggested actions.
- Use here: governance framing for defenses and for the "what should the
  operator have had in place" section of a record.
- Limit: management process, not evidence; citing NIST does not verify any
  fact about a specific incident.
