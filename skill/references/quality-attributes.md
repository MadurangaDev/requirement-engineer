# Quality Attributes (Non-Functional Requirements)

NFRs are where vague words live. The rule: **no adjective without a scale.** "Fast," "secure," "reliable," and "scalable" are not requirements until someone can measure them.

## Category checklist

Walk this list for every system; ask about each category even if the user didn't raise it. The families follow ISO/IEC 25010 (2011 edition; the 2023 revision adds Safety and renames Usability → Interaction capability and Portability → Flexibility) plus a few practical additions.

- **Performance efficiency** — response time, throughput, resource use, capacity
- **Reliability / availability** — uptime, failure recovery, data durability (RTO/RPO), behavior during partial outages
- **Security** — authentication, authorization, audit, encryption, privacy, abuse/fraud
- **Usability / interaction** — learnability, error prevention, accessibility (WCAG level), localization
- **Maintainability** — modularity, testability, observability, deployability
- **Portability / flexibility** — platforms, browsers, devices, cloud/vendor lock-in
- **Compatibility** — interoperability with existing systems, data formats, APIs
- **Safety** — harm to people or property if the system misbehaves (2023 edition)
- **Compliance & data** — legal, regulatory, retention, residency, consent
- **Scalability** — growth in users, data, tenants (state the horizon, e.g. 12 months)

## Planguage specification (Tom Gilb)

Planguage makes a quality attribute measurable by naming the scale, the way to measure it, and three levels of "good enough." Use it for any NFR that matters; simple ones can go straight to EARS, provided the statement carries a number (or `[TBD]`) and a way to verify it.

| Keyword | Meaning |
|---|---|
| **Tag** | Unique ID, e.g. `Performance.SearchResponse` |
| **Gist** | One-line plain description |
| **Scale** | The unit of measure ("seconds from submit to first result rendered, P95") |
| **Meter** | How it will be measured (load test, production monitor, survey) |
| **Past** | Current/baseline level, if a system exists |
| **Must** | Minimum acceptable — below this the release fails |
| **Plan** | The target level |
| **Wish** | Nice-to-have stretch level |

Example:

```
Tag:    Performance.SearchResponse
Gist:   Search feels instant for typical catalog queries
Scale:  Seconds from submit to first results rendered, 95th percentile
Meter:  Synthetic load test, 500 concurrent users, 10 minutes, production-like data
Past:   3.5 s (current v2 system)
Must:   ≤ 3.0 s
Plan:   ≤ 1.5 s
Wish:   ≤ 0.8 s
```

Then express the Plan level as an EARS requirement so it's testable in the SRS: *WHEN a user submits a search, the system SHALL render first results within 1.5 s at P95 under 500 concurrent users.* Keep the Planguage block (`templates/quality-attribute.md`) as the supporting detail and link it from the requirement.

If the user can't give Must/Plan/Wish numbers, don't invent them: record Scale and Meter, mark the levels as open questions, and propose a way to get them (benchmark the current system, check a competitor, ask who gets hurt at what threshold).

## Eliciting NFRs

Users rarely volunteer these. Useful probes:

- **Performance:** "What's the slowest this can be before someone complains or gives up? What's the busiest hour like?"
- **Availability:** "If this were down for an hour, what would it cost? For a day? Who calls whom?"
- **Durability:** "How much data could you afford to lose — a minute's worth? A day's?"
- **Security/privacy:** "Who must never see this data? What would a breach cost you — money, trust, legal exposure?"
- **Scale:** "How many users/records today, and in 12 months? What happens if growth is 10× the plan?"
- **Usability:** "Who is the least technical person who'll use this? Any accessibility obligations?"
- **Maintainability:** "Who will operate this at 2 a.m.? What do they need to see to diagnose a failure?"

## Trade-offs

Quality attributes conflict. Name the conflict and record who decided and why — don't resolve silently.

| Pair | Typical tension |
|---|---|
| Security ↔ Usability | Stronger auth adds friction |
| Performance ↔ Cost | Lower latency needs more infrastructure |
| Availability ↔ Consistency | Staying up during failures can mean serving stale data |
| Flexibility ↔ Simplicity | Configurability adds complexity and test surface |
| Time-to-market ↔ Maintainability | Speed now becomes debt later |

## Common pitfalls

- **Adjective requirements** ("scalable") — no scale, so untestable.
- **Perfection targets** ("100% uptime," "zero defects") — unachievable; ask what level the business would actually pay for.
- **Single-number blindness** — an average response time hides the tail; specify a percentile.
- **Gold-plating** — a Plan level far above what anyone needs, paid for in cost and schedule.
- **NFRs deferred to "later"** — architecture-shaping ones (availability, data residency, multi-tenancy) are expensive to retrofit; flag them early.

## A five-step process (don't dump the whole list)

1. **Show the taxonomy** — present the full category list so nothing is defined in a vacuum.
2. **Reduce it** — pick the 4–8 attributes that genuinely matter for this system (a medical device: safety and reliability; an e-commerce site: performance and availability; an internal tool: usability and modifiability). Copy-pasting 20 generic "-ilities" into an SRS is the **"ilities dump"** anti-pattern.
3. **Prioritize with a trade-off matrix** — for each pair, ask "if these conflict, which wins?" and record the answer and rationale:

   |  | Performance | Security | Usability | Availability |
   |---|---|---|---|---|
   | Performance | – | Sec wins | Perf wins | Avail wins |
   | Security | | – | Sec wins | Sec wins |
   | Usability | | | – | Avail wins |

   Then state the resulting order (e.g. Security > Availability > Performance > Usability) with the reason.
4. **Elicit expectations** per priority attribute, using the probes above plus "what's the current baseline?"
5. **Specify with Planguage** and validate: every attribute has a scale and meter, the Must/Fail and Plan/Goal thresholds exist, trade-offs are signed off, targets are affordable, and each traces to a business objective.

## Planguage vocabulary variants

Gilb's original keywords are Must / Plan / Wish. Wiegers & Beatty's adaptation uses **Fail** (unacceptable below this), **Goal** (the target), **Stretch**, **Wish**, plus **Ambition** for the qualitative statement. The ideas map one-to-one: Must ≈ the line below which it's a **Fail**, Plan ≈ **Goal**. Use whichever vocabulary the team already knows; just be consistent.

## Availability cheat-sheet

Targets sound similar but cost very differently, so convert percentages to downtime before agreeing:

| Availability | Downtime per year (approx.) |
|---|---|
| 99% | 3.65 days |
| 99.5% | 1.8 days |
| 99.9% | 8.8 hours |
| 99.99% | 53 minutes |
| 99.999% | 5.3 minutes |

Ask what an hour of downtime actually costs the business, then work backward to a target worth paying for.

## Another useful taxonomy

Wiegers splits attributes into **external** (visible to users: availability, installability, integrity, interoperability, performance, reliability, robustness, safety, security, usability) and **internal** (visible to builders: efficiency, modifiability, portability, reusability, scalability, verifiability). Handy when separating what users will notice from what the team needs for long-term health. *Robustness* (graceful handling of bad input and unexpected conditions) is worth asking about explicitly; it rarely appears on ISO-derived lists.
