# EARS Format (Easy Approach to Requirements Syntax)

Use EARS for the requirement *statement* itself — it's what turns "the search should be fast" into something a tester can actually pass or fail. Pair it with `templates/acceptance-criteria.md` (EARS for the requirement, Given/When/Then for the test scenarios built on top of it) — they're not competing formats, they answer different questions.

## The five canonical EARS patterns

EARS (Mavin et al.) defines five sentence templates. Pick the one that matches *what kind of behavior* you're describing — the keyword carries meaning.

| Pattern | Template | Use for |
|---|---|---|
| **Ubiquitous** | The [system] SHALL [action]. | Always-true behavior |
| **Event-driven** | WHEN [trigger] the [system] SHALL [action]. | A response to an event |
| **State-driven** | WHILE [state] the [system] SHALL [action]. | Behavior that holds during a state |
| **Unwanted behavior** | IF [unwanted condition] THEN the [system] SHALL [action]. | Errors, failures, abuse, exceptions |
| **Optional feature** | WHERE [feature is included] the [system] SHALL [action]. | Configurable or tiered features |

**Complex requirements** combine keywords, e.g. *WHILE the order is awaiting approval, WHEN the approver rejects it, the system SHALL notify the requester.* Keep nesting shallow (two keywords at most); beyond that, split the requirement or switch to a decision table (`modeling-techniques.md`).

Examples:
- Ubiquitous: *The system SHALL record every inventory change in an audit log.*
- Event-driven: *WHEN stock falls below the reorder threshold, the system SHALL email the procurement manager.*
- State-driven: *WHILE a chemical is flagged hazardous, the system SHALL show a warning icon beside its name.*
- Unwanted behavior: *IF the barcode scanner cannot read a label, THEN the system SHALL allow manual entry of the identifier.*
- Optional: *WHERE the GHS labeling module is installed, the system SHALL generate GHS-compliant labels.*

### Existing documents that use WHEN…THEN

Write new requirements in the canonical form: `THEN` belongs only to `IF` (unwanted behavior). Some teams and tools write `WHEN … THEN … SHALL`; when editing such a document, keep its house style rather than mixing the two.

Add AND/OR conditions inside the trigger for compound cases (`WHEN [event] AND [condition], the [system] SHALL …`), and put the measurable target in the response for performance statements (`… SHALL respond within 2 s at P95`); see `quality-attributes.md` for how to find the number.

## Rules

- One requirement = one testable statement. If a sentence needs "and" to join two unrelated behaviors, split it (see "Compound requirement" in `review-and-validation.md`).
- Always name the actor: "the system," not "it."
- Include the trigger or state. "The system shall display an error message" — when? Under what condition?
- Prefer positive over negative statements ("shall require a valid CAS number before saving" beats "shall not allow saving without one"). Negative requirements are fine for security and safety constraints, but name exactly what is prohibited and for whom.
- Every event-driven requirement should have a matching unwanted-behavior counterpart — see edge case patterns below.

### Shall / should / will / must

- **SHALL** — binding requirement; must be verified.
- **SHOULD** — a goal or recommendation, not mandatory. Legitimate only when you *mean* it as non-binding; record it as a goal/wish, not a requirement.
- **WILL** — a statement of fact about the environment or intent ("The system will replace the spreadsheet process"), not a requirement.
- **MUST** — a constraint or legal obligation, equivalent in force to SHALL; pick one convention per document.

The common failure is "should" written where the stakeholder actually needs it: when you see should/may/might in a requirement, ask whether it's binding and rewrite to SHALL or move it to a goal.

## Edge Case Patterns

Apply these to every requirement, not just the obvious ones:

- **Empty/null:** `WHEN [collection/input] is empty, the system SHALL [display empty state / reject / default]`
- **Boundary values:** `WHEN [value] equals [minimum/maximum], the system SHALL [specific behavior]`
- **Operation failure:** `WHEN [operation] fails, the system SHALL [display error / retry / log]`
- **Unauthorized access:** `IF user is not authenticated/authorized, THEN the system SHALL [redirect / deny / log attempt]`
- **Concurrent access:** `WHEN multiple users access [same resource] concurrently, the system SHALL [conflict resolution behavior]`

## Before calling requirements done

Run the quality checklist in `review-and-validation.md`.

## Bad → Good

| Bad | Good | Why |
|-----|-------|-----|
| "System should be fast" | "WHEN user submits search, the system SHALL return results within 2 seconds" | Vague → measurable |
| "System shall use Redis for caching" | "WHEN user requests frequently accessed data, the system SHALL return cached results" | Implementation detail leaked into a requirement — see Architecture Neutrality |
| Only happy-path documented | Every WHEN paired with an IF…THEN for the failure case | Missing error cases |
| "System should be user-friendly" | "WHEN new user completes onboarding, the system SHALL require no more than 3 clicks to reach the dashboard" | Untestable → testable |
| Two requirements that silently contradict | Conflicts named explicitly and routed to Stage 8 (Analysis) for resolution | Never resolve a conflict by picking a side unilaterally |
