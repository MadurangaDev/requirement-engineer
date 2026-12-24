# Workflow Gates and Scaling

The 16 stages overlap and iterate (elicitation, analysis, and specification run in parallel more than in sequence), but each cluster needs an exit check so you don't build on sand. Use these gates before moving on; if a box is unchecked, either close the gap or record it as an explicit assumption with an owner.

## Gate 1 — Foundation (Stages 1–5)

- [ ] Business problem, objectives, and success metrics are written and agreed (`templates/vision.md`)
- [ ] Every stakeholder class and user class is identified, including admins, support, and auditors
- [ ] System boundary is drawn and agreed (`templates/context-diagram.md`)
- [ ] Scope is explicit: in, out, and future
- [ ] ID conventions and attributes are chosen (`requirements-management.md`)

Don't start broad elicitation before this — every later activity lacks context without it.

## Gate 2 — Elicitation and analysis (Stages 6–10)

- [ ] An elicitation plan names who, which technique, and when (`elicitation-techniques.md`)
- [ ] Each user class has been heard, and every finding has a source and a knowledge state
- [ ] Business rules are catalogued separately; quality attributes have scales
- [ ] Complex logic and lifecycles are modeled and every blank cell resolved (`modeling-techniques.md`)
- [ ] Conflicts are decided or logged as open; priorities are assigned with rationale

## Gate 3 — Specification and validation (Stages 11–12)

- [ ] Requirements are EARS-written, singular, and each has an ID, source, priority, and fit criterion
- [ ] Glossary and data dictionary cover every domain term
- [ ] A review matching the risk level has happened and findings are logged (`review-and-validation.md`)
- [ ] Test sketches exist for the important requirements; no TBDs remain without an owner

## Gate 4 — Baseline and manage (Stages 13–15)

- [ ] Traceability has no orphans and coverage is where you need it
- [ ] Stakeholders have approved the baseline; the version is recorded
- [ ] Change control and an owner for it are in place (`change-control.md`)

## Process anti-patterns

- **Big requirements up front** — trying to finish every phase perfectly before any building. Requirements are perishable; develop them in increments aligned with delivery.
- **Skipping the foundation** — eliciting without vision, scope, or agreed stakeholders.
- **Analysis paralysis** — modeling forever; analysis exists to serve specification.
- **Specification without validation** — a long document thrown over the wall unreviewed; the costliest defects are the ones nobody caught.
- **One-size-fits-all process** — a weekend script doesn't need an inspection board.
- **No iteration after baseline** — baselined doesn't mean frozen; new information still arrives.

## Scale the process to the project

| Size | Typical shape |
|---|---|
| Small (a feature, a tool, under ~50 requirements) | Short vision, `templates/feature-requirements.md`, EARS + acceptance criteria, a self-check; skip formal inspection |
| Medium (a product, ~50–200 requirements) | Vision/PRD, stakeholder register, SRS by feature, business-rule catalogue, walkthrough review, traceability to tests |
| Large (200+ requirements, regulated, or multi-team) | Full chain (vision → BRD → SRS/FRD), data dictionary, formal inspection of the baseline, formal change control, full traceability |

Effort scales with the cost of being wrong, not just the size: a small safety-critical feature earns more rigor than a large internal dashboard.

## Choose the depth of output

Use the smallest output that does the job.

| Situation | Output |
|---|---|
| Clear, non-trivial change; low or moderate risk | **Quick capture** — goal, in/out of scope, assumptions, 3–7 acceptance criteria with verification methods |
| Ambiguous, cross-system, security-sensitive, data-changing, migration, compliance, or costly work; or a hand-off to another person or agent | **Full acceptance brief** (`templates/acceptance-brief.md`) |
| A PRD/issue/plan already exists | **Specification review** (`review-and-validation.md`) — don't restart discovery |
| Trivial edit, obvious fix, active debugging, or criteria already clear | Don't spin up this process unless asked |

Block only on decisions that could cause material security exposure, data loss, an irreversible migration, a contract/API break, meaningful cost, or a destructive external action. For a clear implementation request with no such blocker, record the key assumptions and criteria briefly and proceed. Don't write files, create branches, commit, or call other tools unless the person asked or the workflow requires it, and never put real secrets or production data into criteria, fixtures, or examples.
