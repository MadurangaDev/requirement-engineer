# Quality Attribute — {Tag}

(Planguage specification — see `references/quality-attributes.md`.)

| Field | Value |
|-------|-------|
| **Tag** | e.g. Performance.SearchResponse |
| **Category** | Performance / Reliability / Security / Usability / Maintainability / … |
| **Gist** | One-line plain description |
| **Scale** | Unit of measure and conditions (e.g. seconds to first result, P95) |
| **Meter** | How it will be measured (tool, environment, load profile, duration) |
| **Past** | Current/baseline level (or "none — new system") |
| **Must** (a.k.a. **Fail** threshold) | Minimum acceptable level; worse than this is a failure |
| **Plan** (a.k.a. **Goal**) | Target level |
| **Stretch / Wish** | Ideal level beyond the target / aspirational, not committed |
| **Stakeholders** | Who cares and why |
| **Trade-offs** | Attributes this competes with, and the decision made |
| **Priority** | High / Medium / Low, from the quality-attribute ranking |
| **Traces to** | Business objective this serves |
| **Source / authority** | Who set these numbers |
| **Linked requirement (EARS)** | WHEN … THEN the system SHALL … |
| **Status** | Levels confirmed / open — list any unknown level as an open question |
