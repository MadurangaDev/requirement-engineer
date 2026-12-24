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

### Kiro-style shorthand (also accepted)

Many teams write `WHEN [event] THEN [system] SHALL [response]` and `IF [condition] THEN [system] SHALL [response]` for everything (this is the form used in Kiro's requirements skill). It's fine, and the examples in this skill use it, but note the canonical distinction: **`IF … THEN` marks unwanted behavior; `WHEN` marks a trigger; `WHILE` marks a state.** If the user's team already has a house style, follow it consistently.

Add AND/OR conditions inside the trigger for compound cases (`WHEN [event] AND [condition] …`), and put the measurable target in the response for performance statements (`… SHALL respond within 2 s at P95`) — see `quality-attributes.md` for how to find the number.

## Rules

- One requirement = one testable statement. If a sentence needs "and" to join two unrelated behaviors, split it (see Requirement Granularity Control in the operating discipline).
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

- **Empty/null:** `WHEN [collection/input] is empty THEN system SHALL [display empty state / reject / default]`
- **Boundary values:** `WHEN [value] equals [minimum/maximum] THEN system SHALL [specific behavior]`
- **Operation failure:** `WHEN [operation] fails THEN system SHALL [display error / retry / log]`
- **Unauthorized access:** `IF user is not authenticated/authorized THEN system SHALL [redirect / deny / log attempt]`
- **Concurrent access:** `WHEN multiple users access [same resource] concurrently THEN system SHALL [conflict resolution behavior]`

## Validation Checklist (quick pass, before calling requirements done)

Run this at the point of writing — don't defer all validation to Stage 12. It's a fast gut-check, not a replacement for the fuller IEEE 29148 characteristics list in `templates/srs.md`.

**Completeness**
- [ ] All user roles identified and addressed
- [ ] Normal flow covered
- [ ] Edge cases documented (see patterns above)
- [ ] Error/failure cases handled
- [ ] Business rules captured separately from functional requirements

**Clarity**
- [ ] Precise language, no ambiguous terms (fast, easy, user-friendly, scalable) left unresolved
- [ ] Jargon avoided or defined in the glossary
- [ ] Expected behavior is specific enough to disagree with if wrong

**Consistency**
- [ ] EARS format used throughout
- [ ] Terminology matches the glossary across every document touched
- [ ] No contradictory requirements left unresolved
- [ ] Similar scenarios handled the same way (don't special-case arbitrarily)

**Testability**
- [ ] Every requirement can be verified
- [ ] Success criteria are observable, not subjective
- [ ] Inputs and expected outputs are specified
- [ ] Performance requirements have numbers, not adjectives

## Bad → Good

| Bad | Good | Why |
|-----|-------|-----|
| "System should be fast" | "WHEN user submits search THEN system SHALL return results within 2 seconds" | Vague → measurable |
| "System shall use Redis for caching" | "WHEN user requests frequently accessed data THEN system SHALL return cached results" | Implementation detail leaked into a requirement — see Architecture Neutrality |
| Only happy-path documented | Every WHEN/THEN paired with an IF for the failure case | Missing error cases |
| "System should be user-friendly" | "WHEN new user completes onboarding THEN system SHALL require no more than 3 clicks to reach the dashboard" | Untestable → testable |
| Two requirements that silently contradict | Conflicts named explicitly and routed to Stage 8 (Analysis) for resolution | Never resolve a conflict by picking a side unilaterally |
