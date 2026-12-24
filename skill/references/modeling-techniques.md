# Modeling Techniques

Build a model only when it exposes something prose hides. Each model below also works as a **hidden-requirement detector**: the gaps in the picture are the missing requirements.

## Which model for which question

| You need to understand… | Use | Typical hidden requirement it exposes |
|---|---|---|
| What's inside vs. outside the system | Context diagram | Unlisted external systems, data flows, actors |
| A multi-step, multi-actor workflow | Process / swimlane diagram | Handoffs with no failure path, steps nobody owns |
| What a user is trying to achieve | Use case (levels: goal → user → sub-function) | Alternate and exception flows |
| How an object changes over time (order, account, ticket) | State-transition diagram + state table | Unspecified events in a given state; illegal transitions |
| Combinations of conditions drive a result | Decision table / tree | Missing combinations, contradictory rules |
| What data exists and how it relates | ER / domain model + data dictionary | Ownership, validation, retention, orphan data |
| Who creates/reads/updates/deletes each entity | CRUD matrix | Entities nobody can create, edit, or delete |
| How a user moves between screens | Dialog map | Dead ends, missing cancel/back paths |

## Context diagram

Shows the system as one box with external entities and the data flowing in and out. Do this first — it forces the scope conversation.

```mermaid
flowchart LR
  Customer -->|order, payment details| S[Order System]
  S -->|confirmation, invoice| Customer
  S -->|payment request| PG[Payment Gateway]
  PG -->|payment result| S
  S -->|pick list| WMS[Warehouse System]
```

Check: every arrow is a requirement (an interface), and every external entity is a possible stakeholder or dependency. An external system that appears in the narrative but not in the diagram is a gap.

## Process / swimlane

One lane per actor or system; every handoff crosses a lane boundary — and every crossing needs a "what if it fails or is late" answer.

```mermaid
flowchart LR
  subgraph Customer
    A[Place order]
  end
  subgraph System
    B[Validate order] --> C{Total > 500?}
  end
  subgraph Manager
    D[Approve]
  end
  A --> B
  C -- yes --> D
  C -- no --> E[Ship]
  D --> E
```

## State-transition diagram and state table

For anything with a lifecycle. Draw the diagram, then build the **state × event table** — blank cells are unspecified behavior and each one needs a decision (allowed? ignored? error?).

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Submitted: submit
  Submitted --> Approved: approve
  Submitted --> Rejected: reject
  Approved --> Shipped: ship
  Approved --> Cancelled: cancel
  Draft --> Cancelled: cancel
```

| State \ Event | submit | approve | cancel | ship |
|---|---|---|---|---|
| Draft | → Submitted | ? | → Cancelled | ? |
| Submitted | ? | → Approved | ? | ? |
| Approved | ? | ? | → Cancelled | → Shipped |

Every `?` is a question for the stakeholder: "What should happen if someone tries to cancel a submitted order?"

Resolve every cell into exactly one of four dispositions:

| Disposition | Meaning |
|---|---|
| `→ State / action` | Valid transition (note any guard condition and the action performed) |
| `impossible` | This event can't occur in this state by design |
| `error` | It shouldn't happen, but the system must detect and handle it |
| `no change` | The event occurs and is acknowledged, but the state stays the same |

Each valid transition becomes a requirement: *WHEN [event] occurs and the [object] is in [state], the system SHALL [action] and set the [object] to [new state].* Make sure terminal states (Cancelled, Expired, Archived, Deleted) and exception states (On hold, Failed) are modeled, not just the happy path. A UI "status" label isn't a state model; the model captures every state, transition, and rule.

## Decision table

Use when two or more conditions combine. *Limited-entry* tables use yes/no conditions (2ⁿ rules for n conditions); *extended-entry* tables allow multi-value conditions ("total < $50 / $50–100 / > $100") and are more compact but harder to check for completeness. Prefer a table when completeness matters (regulated or safety-related logic) and a decision tree when the logic is hierarchical and stakeholders need to read it. Conditions must be precise ("order total > $100," not "large order"); two columns with identical conditions and different actions are a contradiction. Rules go in columns; a table with *n* binary conditions should account for 2ⁿ combinations (collapse equivalent ones with "—" for don't-care). Missing or overlapping columns are defects. Template: `templates/decision-table.md`.

## CRUD matrix

Rows = data entities, columns = use cases/functions, cells = C, R, U, D. An entity with no "C" can never exist; no "U" or "D" means records are permanent — a retention and correction requirement waiting to be discovered.

## Entity-relationship / data dictionary

Model entities, attributes, cardinality; then define every data element once in the data dictionary (`templates/data-dictionary.md`): name, type, allowed values, validation, owner, retention. Keep logical (what data exists), not physical (tables, indexes).

## Dialog map

Screens as nodes, user actions as edges. Check for dead ends, missing "cancel/back," error states, and unauthorized-access paths. Wireframes come after the map, not instead of it.

## Common pitfalls

- **Modeling everything** — pick the one or two models that answer the open question.
- **Model/spec drift** — update both when either changes, or delete the stale one.
- **Diagrams as decoration** — if no one resolves the `?` cells, the model added nothing.
- **Design leaking in** — logical models describe the problem, not the database or screen layout.

## Use cases in practice

Use `templates/use-case.md`. Every use case lists **all inputs** in a Data section, a primary course, an error course for each way it can fail, and a **cancel course** for anything the user can interrupt (cancel means deliver *nothing* — no result and no error — so stale results never arrive late). Keep each use case to one responsibility: a *query* returns data with no side effects; a *command* causes a side effect. If a "load" step deletes or updates something, extract it — that's the smell. Names with "and," mixed inputs, or error courses that only belong to half the case mean it should be split. Courses and flows should show the failure branches, not only the happy path.

## Sequence diagrams

When the question is "who talks to whom, in what order?" (especially across systems), a sequence diagram exposes missing responses, timeouts, and retry behavior that a flowchart hides:

```mermaid
sequenceDiagram
  participant U as User
  participant S as System
  participant P as Payment gateway
  U->>S: Place order
  S->>P: Authorize payment
  alt authorized
    P-->>S: Approved
    S-->>U: Confirmation
  else declined or timeout
    P-->>S: Declined / no response
    S-->>U: Payment failed, retry option
  end
```

Every arrow without a reply or failure branch is a question for the stakeholder.
