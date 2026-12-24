# Requirements Management

Development discovers and writes requirements; management keeps them trustworthy over time. This covers attributes, status tracking, baselining, versioning, metrics, requirements-specific risks, and reuse.

## Requirement attributes

Give every requirement a stable ID and a small set of attributes. More than ~10 attributes won't be maintained.

| Attribute | Purpose |
|---|---|
| ID | Never reused, never renumbered |
| Title / statement | The EARS requirement |
| Source / origin | Who or what it came from (stakeholder, regulation, document) |
| Rationale | Why it exists — the link to a goal |
| Type | Business / functional / NFR / constraint / business rule |
| Priority | MoSCoW or score, with rationale |
| Status | See lifecycle below |
| Owner | Person accountable for it |
| Version | Incremented on any change |
| Target release | When it's planned |
| Risk / volatility | How likely it is to change (flag early) |
| Verification | Test, inspection, analysis, or demonstration; test case ID |

## Status lifecycle

`Proposed → Approved → Implemented → Verified` with side exits `Deferred`, `Rejected`, `Deleted`.

- **Proposed** — captured, not yet agreed
- **Approved** — in the baseline; the commitment
- **Implemented** — built (code written / content produced)
- **Verified** — tested against its acceptance criteria
- **Deferred** — valid but moved to a later release
- **Rejected** — considered and declined (keep the record and reason)
- **Deleted** — removed from scope after approval

This management status complements the *maturity* ladder (Draft → … → Baselined) in `reasoning-framework.md`: maturity says how well-understood a requirement is; status says where it is in delivery.

## Baselining and versioning

A **baseline** is a reviewed, approved snapshot of a requirement set that serves as the agreed starting point; later changes go through `change-control.md`. Establish one at the end of the Specification/Validation stages and before major build work. Name baselines (`v1.0`, "Release 2 scope"), record the date and approvers, and keep prior versions retrievable. Version individual requirements and the document; never silently overwrite.

## Tracking and metrics

Report simple, honest measures — a count by status and release, number of changes per month, percentage of requirements with acceptance criteria, percentage traced to a goal, open questions count and age, defects found in review. Rising change rate after baselining signals poor elicitation or unstable scope; a pile of Proposed items signals a decision bottleneck.

## Requirements-specific risks

Watch for, and log in `templates/risk-register.md`:

- Inadequate stakeholder involvement or unavailable decision-makers
- Unclear or shifting scope; creeping requirements
- Ambiguous or untestable requirements
- Overlooked user classes (admins, support staff, auditors)
- Gold-plating (features nobody asked for)
- Minimal specification ("we'll figure it out in code")
- Unrealistic estimates built on unstable requirements
- No change process, or one nobody follows
- Unresolved conflicts between stakeholders

Mitigations are mostly practices already in this skill: stakeholder register, confidence interview, EARS + review, baselining, change control.

## Reuse

When several projects share requirements (login, audit logging, data export, accessibility), keep them as a **catalog** with parameters (e.g. lockout threshold = {N} attempts) rather than rewriting each time. Reuse the requirement *and* its rationale, tests, and constraints; re-validate it in the new context before adopting.

## Common pitfalls

- **Renumbering** — breaks every trace link; use IDs, not positions.
- **Status theater** — marked Verified with no test evidence.
- **Baseline as a cage** — baselines control change, they don't forbid it.
- **Attribute bloat** — unmaintained fields are worse than none.
- **Silent deletions** — mark Deleted/Rejected with a reason so history survives.

## Labeling requirements

Every requirement needs a unique, persistent ID. Options: simple sequence numbers (`FR-12`; fine for small projects), hierarchical numbers (`3.2.1`; shows structure but breaks when you insert), or hierarchical textual tags (`ORD.CHECKOUT.PAYMENT.003`; self-documenting in design and test documents, verbose). Prefer textual tags for large or long-lived projects and plain sequence numbers for small ones. Never reuse or renumber an ID.

## Traceability health checks

Link types worth tracking: **source** (goal → user requirement), **requirement** (user → functional), **design** (requirement → component), **test** (requirement → test case), **dependency** (requirement ↔ requirement). Trace both directions. Run these checks at each milestone:

- **Requirement with no source** — where did it come from? Possible gold-plating.
- **Business goal with no requirements** — a goal with no path to delivery.
- **Requirement with no test** — untestable or untested.
- **Orphan test case** — tests something no requirement asks for.
- **Coverage** = requirements with traces ÷ total requirements; aim for 100% forward and backward.

Pick the tier that fits the project: *minimum* (goal ↔ functional requirement ↔ test), *standard* (add user requirements), or *full* (add design and code). Assign someone to maintain the links — a matrix built once and never updated is worse than none, and so is "trace everything to everything" (every requirement tracing to "improve user experience").

## Writing requirements-risk statements

Use condition–consequence form: **IF** [specific uncertain condition] **THEN** [concrete consequence]. "Requirements might be incomplete" is not a risk; "IF the compliance officer is unavailable during elicitation, THEN regulatory disposal rules will be missed and the system will behave non-compliantly" is. Score exposure = probability × impact on a 1–3 scale each (1–9 total); treat 6+ as needing immediate mitigation. Group risks by where they arise: **elicitation** (missed stakeholder classes, limited access), **analysis** (no models for complex lifecycles, unresolved conflicts), **specification** (TBDs, untestable wording, unquantified NFRs), **validation** (no review scheduled, no representative users), **management** (no baseline, no change control, no traceability). Choose a response for each: avoid, mitigate, transfer, or accept (accept only low-exposure risks), with an owner and a date. Revisit the register at every milestone — requirements risks change as elicitation progresses. Use `templates/risk-register.md`.

## One current document, not a transcript

For a long engagement, keep **a single current requirements document** and update it as answers arrive; don't make the chat history the source of truth.

- Give each independent requirement a meaningful ID; keep shared **goal, scope, and constraints** in one place and link to them rather than repeating them.
- Store each fact once, with its provenance tag (`reasoning-framework.md`) and status.
- Don't store question transcripts, recommendation back-and-forth, or reason logs — store the decision. When an answer settles a question, update the affected requirement and remove the resolved "TBD" in the same pass.
- Keep **independently verifiable obligations separate**: if one action could pass while another fails, they get separate IDs even when one answer settled both.
- Track what is still waiting on a decision and what the next action is.

**After context loss or a session break:** recover from the current document, not from memory. Read the goal, scope, constraints, pending decisions, and the sections you're about to depend on; don't re-read every question. If the document is missing or inconsistent, report the gap and rebuild from facts the person confirms — never invent continuity or silently start over.

**Approval gate:** before asking for approval, review the *whole* current scope — goal linkage, flows, acceptance, conflicts, duplicates, important gaps, remaining unknowns. Present everything and what's still uncertain; only the person's explicit confirmation counts as approval. A meaning-changing edit after approval returns the document to draft; a wording-only change can keep approval.

## Living specification

Treat specs as living: update them in the same change that alters behavior, map stories to tests and use cases to the components that implement them, and expect each clarified rule to add criteria rather than just tidy existing ones. A requirement marked **Verified** needs evidence, not a completion claim.
