# Change Control

Requirements change — that's normal. Uncontrolled change is the problem. This is the Stage 14 playbook: evaluate a proposed change, decide, and keep every artifact honest afterwards. Log each change with `templates/change-request.md`.

## When is it a change?

Once a requirement is **Baselined** (see `reasoning-framework.md` maturity ladder and `requirements-management.md`), any addition, modification, or deletion goes through change control. Before baselining, edit freely but keep the history. Ask on every new request: is it in scope, a clarification of something already in scope, a change to a baselined item, or a future enhancement?

## Process

1. **Submit** — the request, who wants it, and why (the problem, not just the solution).
2. **Triage** — duplicate? already covered? out of scope? Reject or merge here.
3. **Impact analysis** — see below.
4. **Decide** — the change authority (a named person or a change control board) approves, rejects, or defers, with a recorded rationale.
5. **Implement** — update requirements, models, traceability, tests, and docs together.
6. **Verify and close** — confirm the updates landed and affected stakeholders were told.

Small teams don't need a formal board; they do need one named decider and a written log.

## Impact analysis checklist

Trace from the changed requirement through the traceability matrix, then answer:

- [ ] **Requirements and business rules** — what conflicts with or depends on this? Is a documented rule altered?
- [ ] **Quality attributes and compliance** — performance, security, usability, new legal obligations?
- [ ] **Design** — which architecture, components, data structures or external interfaces change?
- [ ] **Already built** — does it touch implemented or deployed requirements, or wait on an unfinished feature?
- [ ] **Tests** — which acceptance criteria and test cases change, break or are added?
- [ ] **Documentation** — which specs, help text, training and glossary entries?
- [ ] **Effort, schedule, cost** — estimate by role, including the cost of not doing it
- [ ] **Risk and value** — new risks, effect on other commitments, what the requester gains
- [ ] **Alternatives** — defer, partial implementation, workaround, cheaper way to get most of it

## Spotting scope creep

Warning signs: "while you're in there…" additions, requirements appearing in conversation with no source, a feature that traces to no goal, estimates that keep growing without a recorded change. Response: name it neutrally ("this is new scope — here's the impact"), route it through the log, and let the decider trade it against something else or move the date.

## Keeping artifacts in sync

After an approved change, walk the Deliverable → Template Map in `SKILL.md`: SRS/PRD/FRD text, user stories, acceptance criteria, traceability matrix, glossary, risk register, priorities. A change applied to one document and not the others is a future conflict.

## Common pitfalls

- **Back-door changes** — verbal agreements that never reach the log.
- **Approve-by-default** — every request accepted because refusing is awkward.
- **Impact analysis by gut feel** — skipped traceability means missed downstream effects.
- **No rejected-change record** — the same request returns every month; record *why* it was declined.
- **Rubber-stamp board** — everything approved without reading the impact analysis, so changes outpace capacity.
- **Bureaucracy for trivia** — scale the process to the risk: typo fixes need no board.

## Change request record

A useful record carries: ID, date, requester, change type (enhancement, defect correction, constraint change, interface change), description, rationale, priority, requirements and other work products affected, implications, effort/schedule/cost estimates, new risks, dependencies, alternatives considered, status (Submitted → Under Review → Approved / Rejected / Deferred → Implemented), and the resolution with its rationale. `templates/change-request.md` has all of these.

## When a criterion can't be met mid-build

If implementation reveals an architectural, platform, or external constraint that makes an acceptance criterion unachievable, don't silently drop it or work around it. Mark it `[revised]`, state the constraint, adjust the scope or verification method, bump the revision number in the brief's revision log (`templates/acceptance-brief.md`), and re-present **only the changed criteria**. Ask for explicit confirmation only if the revision changes a blocking decision or materially weakens a safety or correctness guarantee.
