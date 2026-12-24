# Agile Requirements

Agile doesn't remove requirements engineering; it spreads it out and keeps it just-in-time. The same discipline (clear, testable, traced) applies at a smaller grain and a faster cadence.

## Levels and flow

```
Vision / goals → Epics (large outcomes) → Features → User stories → Tasks
```

- Keep the *vision and constraints* stable and explicit (`templates/vision.md`; NFRs and compliance up front — see `quality-attributes.md`).
- Keep the *backlog* alive: ordered by priority (`prioritization.md`), detailed only as it nears development.
- Elaborate **just in time**: a story two sprints away can be a sentence; one about to be built needs acceptance criteria, edge cases, and open questions closed.

## Story anatomy: the Three Cs

- **Card** — a short statement: *As a [role], I want [capability], so that [benefit]* (`templates/user-story.md`).
- **Conversation** — the discussion that fills in detail; use `elicitation-techniques.md` and `narrative-elicitation.md`.
- **Confirmation** — acceptance criteria that prove it's done (EARS or Given/When/Then — `templates/acceptance-criteria.md`).

## INVEST — is the story healthy?

**I**ndependent · **N**egotiable · **V**aluable · **E**stimable · **S**mall · **T**estable. A story failing "Small" gets split; failing "Testable" gets rewritten; failing "Valuable" gets questioned (why does it exist?).

## Splitting large stories

Split vertically (a thin slice of the whole workflow) rather than by layer. Useful seams:

- Workflow steps (happy path first, then variants)
- Operations (create → view → edit → delete)
- Business-rule variations or data types
- Interface/platform variants
- Happy path vs. error handling (but never ship the happy path without a plan for failures)
- Spike — a timeboxed investigation when the unknown is technical

## Definition of Ready vs. Definition of Done

- **Definition of Ready (DoR)** — what a story needs before the team commits: clear value, acceptance criteria, dependencies known, open questions closed or explicitly accepted, sized small enough. Gate for entering a sprint.
- **Definition of Done (DoD)** — what "finished" means: `templates/definition-of-done.md`. Gate for leaving it.

A simple DoR checklist: [ ] role/value stated · [ ] acceptance criteria written (incl. at least one failure case) · [ ] NFRs that apply are noted · [ ] dependencies identified · [ ] UI/data questions resolved · [ ] estimable and fits one iteration.

## Agile and traceability

Light traceability is enough: Goal → Epic → Story → Acceptance criteria → Test. Keep IDs on stories and tests; the matrix can be the backlog tool itself. Don't drop the goal link — it's what lets you cut scope intelligently.

## When to mix with the heavier documents

Regulated, safety-critical, contract-driven, or multi-vendor projects still need an SRS-level baseline (`templates/srs.md`, IEEE 29148). Agile and formal aren't opposites: keep the specification as a living artifact, change it through `change-control.md`, and elaborate stories from it.

## Common pitfalls

- **Stories as tasks** — "Create users table" isn't a user-visible value.
- **No acceptance criteria** — "done" becomes an opinion.
- **Skipping NFRs** — performance, security, and compliance don't appear in a feature story unless someone writes them down.
- **Backlog as dumping ground** — hundreds of stale stories; prune ruthlessly.
- **"Agile means no documentation"** — it means *just enough*, kept current.
