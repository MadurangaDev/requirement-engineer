# Review and Validation

Stage 12 asks whether the requirements are *right*, *clear*, and *testable* before anyone builds on them. Use this file to choose a review approach, run it, and check the content.

## Choosing a review type

| Type | Effort | Use when |
|---|---|---|
| **Self-check** (author runs the checklist) | Minutes | Always, before anyone else sees it |
| **Peer deskcheck / passaround** | Hours | Small changes, low risk, one or two reviewers |
| **Walkthrough** (author leads, group reacts) | A meeting | Building shared understanding; early drafts |
| **Formal inspection** (Fagan-style) | Days | High-risk or regulated systems; baselining a core spec |

For solo work with Claude, the realistic version is: self-check with the checklists below → produce a Validation Report (`templates/validation-report.md`) → hand it to the human stakeholders for the review meeting.

### Formal inspection in brief

Roles: **author**, **moderator** (runs the process), **reader** (paraphrases each requirement), **recorder** (logs defects), **inspectors** (prepare in advance). Steps: planning → overview → individual preparation → inspection meeting → rework → follow-up. Inspect small chunks (a few pages); log defects, don't fix them in the meeting.

## Content checklist

Run per requirement; cross-check with the IEEE 29148 characteristics (`ieee-standards.md`) and the quick checklist in `ears-format.md`.

**Each requirement is:** singular · unambiguous · verifiable · necessary · feasible · traceable to a goal · written with an actor and SHALL · free of implementation detail.

**The set is:** complete (all actors, flows, failure paths, NFRs, interfaces covered) · consistent (no conflicts, same terms) · non-redundant · prioritized · version-controlled.

## Requirement smells (rewrite or question each)

| Smell | Example | Fix |
|---|---|---|
| Solution disguised as requirement | "Use a dropdown for country" | Ask what the user must accomplish |
| Compound requirement | "Validate input and email the admin" | Split into two |
| Weak verb | "should," "may," "might," "ideally" | Decide if it's binding: rewrite to SHALL, or record it as a goal/wish (see shall/should/will in `ears-format.md`) |
| Vague adjective/adverb | "fast," "easy," "quickly," "robust" | Give a scale and number |
| Escape clause | "if possible," "as appropriate," "where feasible" | Define the condition or drop it |
| Open-ended list | "etc.," "and so on," "such as" | Enumerate, or state the rule that defines membership |
| Undefined term | "premium customer" | Add to glossary with a rule |
| Passive/no actor | "The report is generated" | Name who/what generates it |
| Negative absolute | "The system shall never lose data" | State a measurable durability/RPO target |
| Comparative without baseline | "faster than before" | State the baseline and target |
| Unrealistic absolute | "100% uptime" | Ask what level is worth paying for |

## Testing the requirements

A requirement you can't imagine a test for is a smell. For each important requirement, sketch at least one test case (happy path plus one failure/edge case) and one non-trivial question the test raises ("What data do I need? What exactly is the expected message?"). If writing the test is hard, the requirement is unclear — fix the requirement, not the test. These sketches become the basis for `acceptance-criteria.md` and the Test Case column in the traceability matrix.

## Other validation techniques

- **Prototype review** — put a mock in front of real users; capture reactions as new requirements or corrections.
- **Scenario/conceptual walkthrough** — "Run" a use case through the requirements; stop at every step that has no governing requirement.
- **Glossary audit** — every capitalized domain term resolves to exactly one definition.
- **Traceability audit** — every requirement traces up to a goal; every goal traces down to at least one requirement.

## Output: Validation Report

Use `templates/validation-report.md`: scope reviewed, method, findings by severity, decisions needed, and the recommendation (approve / approve with changes / rework).

## Common pitfalls

- **Reviewing for style, missing substance** — read for missing requirements and conflicts first, wording second.
- **Too-large review packets** — reviewers skim past page ten; chunk it.
- **No author/reviewer separation** — authors can't see their own ambiguities.
- **Defects found but not tracked** — log every one with an owner, or it comes back as a production bug.

## Ten characteristics of a good individual requirement

Use as the per-requirement checklist (it overlaps with the IEEE 29148 list in `ieee-standards.md`; either works, don't run both).

| Characteristic | Test question |
|---|---|
| Complete | Can a developer implement this without asking questions? |
| Correct | Has a stakeholder confirmed it's what they need? |
| Feasible | Has the delivery team confirmed it's achievable? |
| Necessary | What happens if we remove it? Does it trace to a goal? |
| Prioritized | Is it ranked against competing requirements? |
| Unambiguous | Would two readers interpret it identically? |
| Verifiable | Can I write a test for it? |
| Consistent | Does it conflict with any other requirement? |
| Modifiable | Is it stated once and cross-referenced, not duplicated? |
| Traceable | Does it have a unique ID, a source, and a test link? |

## Characteristics of the whole specification

Complete (no TBDs left) · Consistent · Modifiable (each requirement stated once) · Traceable · Correct (validated with stakeholders) · Ranked (priorities assigned) · Unambiguous (glossary covers all domain terms) · Verifiable (every quality attribute has a fit criterion).

## Defect taxonomy and severity

Classify every finding so patterns show up:

| Type | Meaning | Example |
|---|---|---|
| Ambiguity | More than one interpretation | "Process transactions quickly" |
| Incompleteness | Missing information needed to build or test | "Validate the input" (which input? what rules?) |
| Incorrectness | Doesn't reflect the real need | Says 30-day alert; stakeholder needs 60 |
| Inconsistency | Contradicts another requirement | 3-second response in one section, 5 in another |
| Unverifiability | No objective way to check | "Shall be intuitive" |
| Infeasibility | Can't be done within constraints | "Respond in 1 ms for all queries" |
| Redundancy | Same requirement in several places, slightly different | Name validation in three sections |
| Gold-plating | Nobody asked for it | An auto-suggest feature in no story |

Severity: **Critical** (blocks build or creates a safety/compliance risk) · **Major** (likely rework) · **Minor** (wording, style). Track defects per section and per type — a cluster tells you where elicitation or analysis was weak. Log findings; don't fix them during the review meeting.

## Deriving tests from requirements

Writing tests *before* code validates the requirements themselves: if you can't write a test, the requirement is defective; test steps force vague terms to be resolved; scenarios reveal conditions nobody specified.

| Source | Tests to derive |
|---|---|
| Use cases / flows | One per main flow, one per alternate flow, one per exception flow |
| Each SHALL statement | At least one positive, one negative, and boundary tests for any numeric, date, or text limit |
| Business rules | One per rule outcome, plus boundary cases at each threshold |
| State models | One per valid transition and one per invalid transition (every blank cell in the state table) |
| Data dictionary | Boundary and invalid-value tests per constrained field |
| Quality attributes | Measurement against the fit criterion (Scale/Meter/Plan) |

**Fit criterion** = the quantified threshold that makes a requirement verifiable ("≤ 3 s for 95% of queries with up to 1,000 records"). Any requirement containing an unmeasurable term needs one before it's considered testable.

## Review anti-patterns

- **No checklist** — reading requirements like a novel finds a fraction of the defects.
- **Author reviews own work** — blind spots stay invisible.
- **Review too late** — review increments as they're written, not one giant pass at the end.
- **Fix during the meeting** — log, then fix afterwards.
- **Happy-path-only tests** — if all tests come from main flows, the failure behavior was never specified.

## Reviewing an existing specification

When the person hands you a PRD, issue, plan, or criteria, review it instead of restarting discovery: find missing scope boundaries, unsafe or silent assumptions, contradictions, and unverifiable requirements ("the system shall be fast"), then return corrected or supplemental criteria. Reconcile an issue's original description against later comments and verified evidence — don't assume the body is current (`reasoning-framework.md`, claimed vs. verified).

## Purpose-failure counterexamples

Passing every written requirement doesn't prove the user's purpose is met. For each important area, ask: *could all of these requirements be satisfied and the user still fail at what they came to do?* Look for the counterexample (the report that is accurate but arrives after the decision was made), then add or tighten the condition that closes it. Keep two questions separate: *does it behave as specified?* and *does it help the user?* — and don't invent user records or judgments to claim the second one passed.

## Judging review feedback

Weigh a criticism by its **source or a counterexample** — what in the source material it contradicts, or a concrete case that breaks the requirement — not by votes, confidence, or how many people repeated it. Apply accepted feedback by fixing the current requirements; keep justified deferrals. Re-reading your own draft in a different "role" in the same conversation is not an independent review; call it a self-check, and use a human or separate reviewer when independence matters.
