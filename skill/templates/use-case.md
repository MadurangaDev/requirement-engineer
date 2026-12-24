# Use Case: {UC-ID} — {Name}

**Actor(s):** {Primary and secondary actors}
**Trigger:** {What starts this use case}
**Preconditions:** {}
**Postconditions (success):** {}

## Data (list ALL inputs)
- {Input 1 — type, source, constraints}
- {Input 2}

## Primary course (happy path)
1. {Actor/command} executes "{command}" with the data above.
2. The system {fetches / validates / checks} the data.
3. The system {creates / transforms} {domain objects} from the valid data.
4. The system delivers {domain objects}.

Steps are atomic (one action each), in active voice ("the system validates…", not "data is validated").

## Alternative courses
**A1 — {Valid alternative condition}:** {Steps with a different, still-successful outcome}

## Error courses (one per way it can fail)
**E1 — {Failure, e.g. invalid data}:** The system delivers {specific error}.
**E2 — {Failure, e.g. no connection / unauthorized / timeout}:** The system delivers {specific error}.

## Cancel course (required for network, long-running, or interruptible operations)
1. The system delivers **nothing** — no result and no error — so a stale response never reaches the user after they've moved on.

## Business rules involved
- {BR-ID}

## Non-functional notes
{Performance, security, or timing constraints specific to this use case}

## Single-responsibility check
- [ ] The name has no "and"
- [ ] It is either a **query** (returns data, no side effects) or a **command** (causes a side effect) — not both. A "load" that also deletes or updates is the smell; extract the mutation into its own use case.
- [ ] Error courses all belong to this one responsibility
- [ ] If it's reused by several features, it's extracted as a shared use case
