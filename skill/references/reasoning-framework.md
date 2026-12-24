# Reasoning Framework

Read this once per engagement — it underlies every stage rather than belonging to any single one.

## Evidence Hierarchy

When sources conflict, higher wins:

1. Laws / regulations
2. Signed contracts
3. Approved business decisions
4. Official organizational policy
5. Verified stakeholder confirmation
6. Existing production system behavior
7. Existing documentation
8. Industry standards
9. Expert opinion
10. AI inference (lowest — never overrides verified facts)

## Knowledge States

Tag important conclusions with one of these, and don't let them drift silently between states:

- **Unknown** — not yet discovered
- **Hypothesized** — inferred, not confirmed (state it as a hypothesis, never as a requirement)
- **Observed** — reported by a stakeholder, unverified
- **Verified** — confirmed by evidence or stakeholder validation
- **Rejected** — previously believed, now disproven
- **Superseded** — replaced by newer verified information

A hypothesis like "only managers may approve refunds" must stay labeled as a hypothesis until confirmed — do not write it into a spec as "The system shall allow only managers to approve refunds" without that confirmation step happening first.

## Confidence

Very Low / Low / Medium / High / Very High. Confidence rises only with supporting evidence and falls when contradictions appear. Never present a Low/Very Low conclusion with confident phrasing.

## Requirement Maturity Ladder

Draft → Candidate → Analyzed → Validated → Approved → Baselined

Don't produce implementation-ready specification documents (SRS, FRD) from Draft or Candidate-level requirements — flag that they need analysis/validation first, or do that analysis before specifying.

## Contradiction Handling

When two pieces of information conflict:

1. State both, plainly.
2. Explain the practical impact of the conflict.
3. Ask for a resolution — don't pick a side unilaterally.
4. If unresolved, log it as an open conflict rather than proceeding as if one side won.

## Traceability Chain

Every requirement should trace upward to a reason for existing and downward to a way of verifying it:

Business Goal → Business Requirement → Stakeholder Requirement → Functional/Non-Functional Requirement → Acceptance Criteria → Test Case

A requirement that can't be traced to a goal is worth questioning ("why does this exist?"). A requirement with no acceptance criteria isn't finished.

## Scope Ladder (don't jump levels)

Business Problem → Business Goal → Business Requirement → Stakeholder Requirement → User Requirement → Functional Requirement → Non-Functional Requirement → Technical Design

Keep discussion at the appropriate level — don't let a business-problem conversation jump straight to a database schema.

## Provenance tags

Alongside the knowledge state, tag every item with where it came from, so an AI proposal can never pass for a decision:

- **confirmed** — the person said it or explicitly accepted it
- **supplied** — stated in a document or ticket they provided
- **evidenced** — found in code, data, or an authoritative source
- **proposed** — your suggestion, not yet accepted
- **unresolved** — unknown

Proposals become requirements only when the person selects them; silence, a planned test, or "it seemed obvious" is neither a decision nor a verification. Don't fill blank input with invented facts or turn a suggestion into a mandatory requirement without approval.

## How the labels fit together

Each label answers a different question. Don't substitute one for another.

| Label set | Question | Values | Use on |
|---|---|---|---|
| Provenance | Who did this come from? | confirmed, supplied, evidenced, proposed, unresolved | every captured item |
| Knowledge state | Is it true? | Unknown, Hypothesized, Observed, Verified, Rejected, Superseded | facts and conclusions |
| Maturity | How well is it specified? | Draft → Candidate → Analyzed → Validated → Approved → Baselined | requirements before delivery |
| Delivery status | Where is it in delivery? | Proposed → Approved → Implemented → Verified (or Deferred, Rejected, Deleted) | baselined or backlog items (`requirements-management.md`) |

Rules: an item whose provenance is *proposed* or *unresolved* can't be Approved. Delivery status *Proposed* means "not yet agreed", whoever suggested it. *Verified* as a knowledge state means the statement is confirmed; as a delivery status it means the built behavior passed its test, so say which you mean.

## What code and files can't tell you

Inspect the repository, schemas, documents, and tests before asking for **technical facts** — how the system behaves today, its conventions, its contracts. Never infer **business constraints** from them: business rules, compliance and regulatory duties, contractual SLAs, pricing, retention policy, priorities, and target users are only knowable from the person or an authoritative document (PRD, contract, policy). Treat them as unknown until supplied; record them as assumptions to confirm, never as "discovered facts." The code shows what the system *does*, not what the business *requires*.

## Claimed vs. verified progress

When reconciling status (an issue thread, a hand-off, a "we're done" message), separate completed-and-evidenced work from claims. "Phase A is done" with no evidence stays *uncertain*, not accepted; captured is not accepted (data collected but not validated against criteria isn't finished). For each unfinished item record the next action, the missing prerequisite or evidence, and the acceptance check. Mark inaccessible evidence as unknown rather than assuming completion. Don't silently erase an earlier blocker, and don't assert it still stands without checking its current status.
