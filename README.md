# Requirement Engineer

> A Claude skill that turns Claude into an active Requirements Engineer / Business Analyst — not a note-taker. It discovers the real need behind a stakeholder request, hunts for hidden requirements, writes testable specs, and keeps every generated document (BRD, SRS, user stories, traceability matrix, etc.) consistent with each other.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v1.1.1-blue.svg)](CHANGELOG.md)

---

## Why this exists

Most "write me an SRS" prompts just transcribe whatever you say. This skill is built to push back: it separates facts from assumptions, flags vague language before it becomes an ambiguous requirement, surfaces business rules hidden inside casual descriptions of how a process works, and refuses to silently paper over conflicting requirements.

---

## Download & Install

### Option 1 — Direct download (recommended)

Download the `.skill` file directly — no cloning required:

**[⬇️ Download requirement-engineer.skill](https://github.com/MadurangaDev/requirement-engineer/releases/download/v1.1.1/requirement-engineer.skill)**

Then install it in Claude Chat:

```text
Customizations → Skills → + → Create Skill → Upload a Skill
```

Select the downloaded `requirement-engineer.skill` file and complete the installation.

If you want to install in Claude Code:

```bash
mkdir -p ~/.claude/skills
unzip requirement-engineer.skill -d ~/.claude/skills/
```

### Option 2 — Clone the repository

```bash
git clone https://github.com/MadurangaDev/requirement-engineer.git
cd requirement-engineer
mkdir -p ~/.claude/skills
cp -r skill ~/.claude/skills/requirement-engineer
```

---

## Core capabilities

- **16-stage workflow** — from project context discovery through deliverable generation, with a routing rule that skips the full march for a single quick deliverable.
- **EARS format** — the five canonical patterns (ubiquitous, event-driven, state-driven, unwanted-behavior, optional), so requirements are testable by construction.
- **Narrative elicitation** — feed it a description of how a process works ("customer pays, then we ship") instead of answering a questionnaire, and it'll extract the business rules, failure paths, and implied actors hiding in the description.
- **Confidence-driven interview** — say *"interview me until you're confident about what I actually want"* and it will persist across many turns, tracking confidence per dimension (problem, scope, flows, hidden requirements, NFRs, architecture, priorities, risks) and specifically hunting for the gap between what you say you want and what you actually want.
- **Measurable quality attributes** — performance, security, reliability and other NFRs get a scale and target (Planguage), not adjectives.
- **Models as gap detectors** — state tables, decision tables and CRUD matrices expose requirements nobody mentioned.
- **Review, change control and prioritization** — defect taxonomy, requirement smells, impact analysis, MoSCoW/WSJF/Kano.
- **IEEE-honest documentation** — the SRS structure is grounded in ISO/IEC/IEEE 29148:2018 (successor to IEEE 830), and the skill is explicit about which artifacts (PRD, DoD, EARS) are industry convention rather than formal standards, instead of implying false certification.
- **Traceability by default** — every requirement is expected to trace back to a business goal and forward to acceptance criteria and a test case.

---

## Example usage

```
"Interview me until you're confident about what I actually want for this project."
"I'm building a subscription seat-management feature — here's how it currently works: ..."
"Write me an SRS for this in IEEE format."
"Give me a fast requirements doc for just this one feature."
"Validate these requirements against the quality checklist."
```

---

## What's inside

```
skill/
├── SKILL.md                          orchestrator: role, 16-stage workflow, intent router, deliverable map
├── references/
│   ├── reasoning-framework.md        evidence hierarchy, knowledge states, maturity ladder
│   ├── confidence-interview.md       persistent "interview me until confident" mode (answer options, past-behavior probes)
│   ├── interview-modes.md            three interview formats, Round 0 topology gate, clarity scoring, challenge moves, stop rules
│   ├── clarifying-questions.md       vague-ticket teardown, question bank by dimension, answer → artifact map
│   ├── domain-language.md            one term per concept across every artifact
│   ├── narrative-elicitation.md      mining a described workflow for hidden requirements
│   ├── elicitation-techniques.md     technique selector, interview progression, Mom Test, signal tags
│   ├── ears-format.md                five canonical EARS patterns, shall/should/will, edge cases
│   ├── quality-attributes.md         NFR taxonomy, Planguage, trade-off matrix, availability cheat-sheet
│   ├── modeling-techniques.md        context/process/state/decision/CRUD/ER models as gap detectors
│   ├── prioritization.md             MoSCoW (60/20/20, litmus test), value/cost/risk, $100, pairwise, Kano, WSJF
│   ├── review-and-validation.md      review types, quality checklist, defect taxonomy, requirement smells, test derivation
│   ├── change-control.md             triage, impact analysis, impact checklist, scope creep
│   ├── requirements-management.md    attributes, status, baselining, labeling, traceability health, risk statements
│   ├── agile-requirements.md         INVEST, story splitting, DoR/DoD, just-in-time elaboration
│   ├── workflow-gates.md             exit checklists per phase, process anti-patterns, scaling to project size
│   ├── ieee-standards.md             IEEE/ISO 29148 vs. industry convention
│   ├── stage-01-context-discovery.md
│   └── stages-02-05.md · stages-06-10.md · stages-11-16.md
├── templates/                        25 fill-in templates (vision, BRD, PRD, SRS, FRD, user story, use case,
│                                     acceptance criteria, DoD, business-rule catalogue, decision table,
│                                     data dictionary, context diagram, Planguage NFR, prioritization matrix,
│                                     validation report, traceability matrix, risk register, stakeholder
│                                     register, glossary, change request, single-file feature requirements, interview spec,
│                                     acceptance brief, model spec + API contract)
└── examples/                         ecommerce · healthcare · saas · mobile-app · requirement-rewrites
```

---



## Acknowledgments

The EARS format section, edge-case patterns, and validation checklist (now part of `review-and-validation.md`) were adapted from an MIT-licensed [requirements-engineering skill](https://github.com/jasonkneen/kiro/blob/main/skills/requirements-engineering/) by the **[Kiro Team](https://github.com/jasonkneen/kiro)**, then integrated into this skill's broader 16-stage workflow and cross-referenced against IEEE 29148.

v1.1.0 was informed by reviewing other requirements and specification skills: [jdm4pku/RE-Skills](https://github.com/jdm4pku/RE-Skills) (based on Karl Wiegers & Joy Beatty's *Software Requirements*, 3rd ed.), Kiro's requirements-engineering skill, an Ouroboros-inspired "deep interview" skill with ambiguity scoring, an intent-driven-development skill built around acceptance briefs, a BDD/use-case specification skill, and SpecFrame. Topics, checklists, and techniques were compared against this skill to find gaps; all text here is written independently. Techniques named in the skill (EARS, Planguage, Fagan inspection, MoSCoW, INVEST, decision tables, the "Mom Test") are established practices credited to their originators.

---

## License

MIT — see [LICENSE](LICENSE) for details.
