# Clarifying Questions — Tearing Down a Vague Request

Use when a ticket, brief, or one-liner is under-specified and you need to pin it down **before** writing any artifact. Skip it when the requirement is already precise. For persistent interviewing see `confidence-interview.md`; for a described workflow see `narrative-elicitation.md`.

## Principles

- **The conversation is the value, not the format.** If you write user stories or Given/When/Then without asking anything, you encoded your own assumptions.
- **Crush assumptions.** Any unstated term, source, timing, or failure mode is an assumption someone will resolve differently.
- **No question is too silly.** "What is a *report*?" and "What does *load* mean?" expose the biggest gaps.
- **Timebox it.** Fifteen to twenty minutes of focused clarification usually sharpens a requirement; it's far cheaper than rework. Stop when the artifacts write themselves.
- **Every answer should map to an artifact** (below). If it doesn't, it wasn't about this feature — or you've found an artifact the feature needs.

## The lousy-ticket teardown

A ticket can look complete (story, narrative, Given/When/Then) and still be unbuildable because every word hides an assumption:

```
Story: Reports
As a user
I want the app to show the reports
So I can see the reports

Given a user / When the user opens reports / Then the reports are displayed
```

Interrogate each phrase:

| Phrase | Question it forces |
|---|---|
| "a user" | *Which* user? Roles, new vs. returning, online vs. offline, admin vs. customer — do they experience it differently? |
| "the reports" | What *is* a report? A list of what, whose, ordered how? |
| "show" / "load" | From where — live data, a snapshot, both? Who refreshes it? |
| "show the reports" | What happens when it **fails**: no connection, bad data, nothing to show? |
| "so I can see the reports" | That restates the action. What's the real *value* the user gets? |
| "are displayed" | Fresh or saved data? How stale is too stale? |

The ticket isn't *wrong*; it's under-specified. Reject a "so that" that merely repeats the "I want."

## Question bank by dimension

Ask the dimensions the feature's behavior warrants, not all of them every time.

| Dimension | Ask | Feeds |
|---|---|---|
| **User types** | Who uses it? Do different roles or situations behave differently? | One narrative/story per distinct user type |
| **Value** | What does the user actually *gain*? | The "so that" of each story; priority |
| **Source** | Where does the data come from? What's the fallback order? | Use cases, flowchart, interface requirements |
| **Connectivity** | What happens with no connection or a slow one? | Offline story, failure courses, NFRs |
| **Error modes** | How can it fail — invalid data, timeout, unauthorized, server error? | One error course/criterion per failure |
| **Empty & edge states** | What if there's nothing to show — success or error? | Empty-state criteria |
| **Freshness / expiry** | Does data go stale? After exactly how long? Then what? | Time-based acceptance criteria, business rules |
| **Data shape** | What fields exist? Required vs. optional? Types, limits? | Model spec, data dictionary, API contract |
| **Cancellation** | Can the user interrupt (navigate away, close)? What should happen then? | Cancel course |
| **Concurrency & order** | Can it run twice at once? Does order matter? Replace or merge? | Use-case steps, acceptance criteria |
| **Permissions** | Who may see or do this? What must never be exposed? | Security requirements, "must not" criteria |
| **Volume & growth** | How many, how often, how much growth? | Quality attributes |

Freshness and empty states are the two most often left as silent assumptions; each answer usually *adds* a scenario rather than refining one.

## Answer → artifact

| An answer like… | …becomes |
|---|---|
| "There are online and offline users, and they differ" | Two stories/narratives |
| "Offline shows the last saved version" | An offline story and a "load from local copy" use case |
| "Saved data is good for seven days" | Valid / expired / empty acceptance scenarios and a business rule |
| "An empty list is fine; a missing single item is an error" | Empty-success vs. not-found-error courses |
| "Users can leave before it finishes" | A cancel course |
| "Each item has an id and name; notes are optional" | Model spec and API contract with optionality shown |
| "The endpoint isn't decided but the data shape is" | A contract with the URL marked `TBD` — agree the shape before the address exists |

Expect clarified rules to *add* criteria: specifications are living, and the seven-day rule above wasn't in the original ticket until someone asked about freshness.

## Why clarifying pays off (for when someone says "no time for specs")

It breaks work into estimable, testable, deployable tasks; improves understanding before you commit to a design; lowers the cost of context-switching (you can leave and return); cuts miscommunication and rework; turns each course into a test; gives the team one vocabulary; enables delegation (you can't hand off a task nobody can read); removes mid-implementation "wait, what should happen if…"; and documents the feature as a side effect. The delegation point usually lands: an unspecified task is one you have to keep doing yourself.

## Guardrails

- Don't write artifacts before asking; don't present your assumptions as requirements.
- Don't accept a "so that" that restates the action.
- Don't leave freshness, empty states, or error modes as silent assumptions.
- Don't gold-plate the clarification — timebox, then specify.

## Verification

- [ ] Every vague term was questioned, not assumed
- [ ] User types, value, source, errors, empty states, freshness, and cancellation were each asked about where relevant
- [ ] Each answer maps to a concrete artifact
