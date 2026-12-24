# Changelog

All notable changes to this project are documented here.

## [1.1.1] - 2026-12-24

### Added
- Explanations of the $100 test, pairwise comparison, Kano and WSJF
- A table showing how provenance, knowledge state, maturity and delivery status relate
- State table, decision table and Planguage block in the domain examples

### Enhanced
- `feature-requirements.md` now has requirement IDs, goal and source, priority and verification
- Domain examples now use requirement IDs

### Changed
- Interviews default to one question per turn with an 80% clarity threshold (90% for regulated or safety-related work)
- Quality attributes: Planguage blocks are required for the ones that matter, a number and verification method for all
- EARS examples and templates use the canonical form (`THEN` only after `IF`)
- One quality checklist, in `review-and-validation.md`; validation report uses the same defect categories
- Definition of Done now moves requirements to Verified
- Download link and version badge updated

### Removed
- Duplicate quality checklists and the duplicate change-impact checklist

### Fixed
- Reference to a "Requirement Granularity Control" section that did not exist
- Tool-specific name `ask_user_input_v0` in the interview guide

## [1.1.0] - 2026-12-24

### Added
- `references/quality-attributes.md` — NFR taxonomy, five-step process (reduce → prioritize → specify), Planguage with Fail/Goal vocabulary, trade-off matrix, availability cheat-sheet
- `references/modeling-techniques.md` — model-selection guide with Mermaid examples; state × event tables with four cell dispositions, decision tables, CRUD matrices as hidden-requirement detectors
- `references/elicitation-techniques.md` — technique selector and combinations, three question types, past-behavior ("Mom Test") probing, requirement signal tags
- `references/review-and-validation.md` — review types, ten requirement characteristics, defect taxonomy and severity, test derivation from requirements, requirement-smell table
- `references/prioritization.md`, `change-control.md`, `requirements-management.md`, `agile-requirements.md`, `workflow-gates.md`
- Templates: business-rule catalogue, decision table, data dictionary, context diagram, Planguage quality attribute, prioritization matrix, validation report
- `examples/requirement-rewrites.md` — ten before/after rewrites of common defects
- `SKILL.md`: intent router, new deliverable rows, "no adjective without a scale", "models are gap detectors", "teach while doing", and "[TBD — needs input from …]" rules
- Confidence interview: answer-options protocol, past-behavior probes, gate before document generation
- `references/interview-modes.md` — one-at-a-time, batched numbered, and frontier (design-tree) formats; Round 0 topology gate; weighted clarity scoring with thresholds; contrarian/simplifier/ontologist moves; stopping rules; approval gate
- `references/clarifying-questions.md` — vague-ticket teardown, question bank by dimension with the artifact each answer feeds, "so that must not restate the action"
- `references/domain-language.md` — ubiquitous language, renaming pattern, alignment checklist
- Templates: interview spec (provenance-tagged, assumptions exposed and resolved), acceptance brief (quick capture and full, with "must not", verification method, risk review, revision log), model spec + API contract (property tables, optionality by omission, collection-empty vs. not-found)
- Rules: code can't tell you business requirements; provenance tags (confirmed / supplied / evidenced / proposed / unresolved); claimed vs. verified progress; smallest-output-that-does-the-job and what justifies blocking; look it up before you ask
- Requirements management: one current document (not a transcript), recovery after context loss, approval gate, living specification
- Review: existing-spec review mode, purpose-failure counterexamples, judging feedback by source or counterexample
- Change control: handling a criterion that can't be met mid-build (`[revised]`, revision log)
- Diagnostic table in `SKILL.md` (symptom → first check → smallest fix → deep dive); prototyping-to-validate section in elicitation techniques; sequence-diagram and use-case guidance in modeling techniques

### Changed
- EARS reference now uses the five canonical patterns (ubiquitous, event-driven, state-driven, unwanted-behavior, optional) and explains shall/should/will/must; the Kiro-style `WHEN…THEN` shorthand is kept as an accepted variant
- IEEE 29148 characteristics corrected to the 2018 lists (individual requirement and requirement set); added ISO/IEC 25010, Planguage and Fagan notes
- Risk register (condition–consequence statements, exposure score, response type), change request (impact fields, status, resolution), business-rule catalogue (rationale, volatility, effective date), traceability matrix (coverage checks) templates expanded
- MoSCoW guidance adds the 60/20/20 allocation and the "no workaround" Must test
- Use-case template now has a Data section, alternative/error/cancel courses, and a single-responsibility check
- Acceptance-criteria template adds the AC format with prohibited side effects and verification method
- Stage guides 6–10 and 11–16 point to the new references

## [1.0.0] - 2026-07-04

### Added
- Initial release: 16-stage workflow, EARS format, narrative elicitation, confidence interview, templates and domain examples
