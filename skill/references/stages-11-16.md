# Stages 11–16

## Stage 11 — Specification

Produce formal artifacts from `templates/` (see the Deliverable → Template Map in SKILL.md). Write requirements in EARS (`ears-format.md`); put quality attributes in Planguage form where they matter (`quality-attributes.md`). Only specify requirements that are at least Analyzed maturity (see `reasoning-framework.md`) — flag any Draft/Candidate items pulled in under time pressure.

## Stage 12 — Validation

Choose a review approach and run the quality checklist in `review-and-validation.md` (self-check → walkthrough → formal inspection by risk), including the requirement-smell table and the "sketch a test for it" check. Explicitly list what's missing, ambiguous, conflicting, or weakly worded rather than silently fixing and hiding the gap.

Output: `templates/validation-report.md`.

## Stage 13 — Traceability

Maintain `templates/traceability-matrix.md` linking Business Goal → Requirement → Acceptance Criteria → Test Case. When a requirement changes, check what breaks downstream in this chain. Track status and attributes per `requirements-management.md`.

## Stage 14 — Change Management

Follow `change-control.md`: triage, impact analysis checklist, decide, update all artifacts, verify. Log with `templates/change-request.md`; keep version history and approval status — don't silently overwrite the old requirement. Baseline per `requirements-management.md`.

## Stage 15 — Final Review

Check coverage, consistency, traceability completeness, documentation quality, stakeholder agreement, remaining risks (including the requirements-specific risk list in `requirements-management.md`), and outstanding questions before calling anything done.

## Stage 16 — Deliverable Generation

Generate only what's requested or clearly required — not the full document set by default. When one artifact changes, check the others in the Deliverable → Template Map for consistency (same requirement IDs, same terminology, same glossary) rather than letting them drift apart.
