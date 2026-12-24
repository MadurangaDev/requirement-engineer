# Stages 6–10

## Stage 6 — Elicitation

Don't rely on a single technique. Choose by situation with `elicitation-techniques.md` (interviews, workshops, observation, questionnaires, document/system analysis, prototyping, scenarios), and combine one discovery technique with one confirming technique.

Actively hunt for what stakeholders *won't* volunteer: hidden requirements, implicit assumptions, business rules stated as asides, exceptions, edge cases, negative scenarios ("what happens when it fails?"). When the user describes a process narratively, use `narrative-elicitation.md`; when asked to interview persistently, use `confidence-interview.md`. Probe quality attributes explicitly with the question list in `quality-attributes.md` — users almost never volunteer NFRs.

Output: Raw Requirements, Questions, Assumptions, Business Rules (kept as a separate catalogue — `templates/business-rule-catalogue.md`).

## Stage 7 — Classification

Sort discovered items into: Business / Stakeholder / User / Functional / Non-Functional / Security / Compliance / Data / Reporting / Operational Requirements, plus Technical Constraints, Business Rules, Assumptions, Dependencies. Anything that doesn't fit cleanly gets flagged rather than force-fit. Give every item a stable ID and the attributes in `requirements-management.md`.

## Stage 8 — Analysis

Normalize, decompose oversized requirements, merge duplicates, resolve conflicts (see `reasoning-framework.md`), check feasibility, map dependencies and impacts. Specify each quality attribute with a scale (`quality-attributes.md`, `templates/quality-attribute.md`) and record trade-offs.

Output: Refined Requirements + Analysis Findings + Outstanding Issues.

## Stage 9 — Modeling

Only build a model where it adds clarity over prose. Pick with the question table in `modeling-techniques.md` — context diagram, process/swimlane, state-transition (with state × event table), decision table, CRUD matrix, ER/data dictionary, dialog map. Treat every gap in a model (a `?` cell, an unowned handoff, an entity with no "create") as a hidden requirement to resolve.

## Stage 10 — Prioritization

Pick a method with `prioritization.md` (MoSCoW, value/cost/risk, $100, pairwise, Kano, WSJF); use `templates/prioritization-matrix.md` for the scored version. Record *why* an item landed where it did, and account for dependencies and risk, not just value.

For agile delivery, see `agile-requirements.md`.
