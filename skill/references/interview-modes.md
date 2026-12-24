# Interview Modes, Scoring, and Challenge Moves

The detailed machinery behind `confidence-interview.md`. Read that first for the mindset (persist until confident; hunt the gap between what people say and what they want); read this when you need formats, a scoring rubric, or ways to unstick a stalled interview.

## Choosing a format

| Situation | Format |
|---|---|
| Many independent unknowns; the person wants to answer fast (phone, little time) | **B — Batched numbered round** |
| Vague idea, unstable core entities, high stakes, or answers keep shifting | **A — One question at a time, with scoring** |
| A knowledgeable person and a decision tree with clear dependencies | **C — Frontier rounds** |

A sensible default for a new project: run the Round 0 topology gate, use **B** for the independent big-picture questions, then drop to **A** for whatever stays fuzzy. Say which format you're using and why; switch if it isn't working.

## Round 0 — lock the topology first

Before depth-first questioning, list the top-level components that can succeed or fail independently (usually 1–6: e.g. *ingestion, normalization, review UI, export*) and ask the person to confirm: *add, remove, merge, split, or defer any?* Lock the list. Why: people describe the part they care about in detail and skip the rest, so unchecked interviews overfit to the most-described component and leave its siblings vague.

- Score and question **each active component**; when several are equally weak, rotate rather than staying on the last one.
- Record deferrals with the reason; deferred components are excluded from the clarity math but stay listed in the final spec.
- One component? Carry on as normal.

## Format A — one question at a time

- Ask one question per turn, aimed at the **weakest dimension of the weakest component**. State, in a line, which one and why it's the bottleneck.
- Word it so that **"yes" accepts your recommended answer** ("I'd suggest X because Y — is that right, or is it Z?"). Agreement should never require saying no first; offer 2–4 likely options plus "something else" (`confidence-interview.md`).
- Aim at assumptions, not feature lists: "what are you assuming?" beats "what do you want?"
- **Look up facts before asking.** If the answer is in the repo, the docs, or an earlier message, read it and confirm ("I found X in Y — should this follow that pattern?") instead of making the person rediscover it. Only the human can supply business rules, priorities, and intent; code and files can't (`reasoning-framework.md`).
- Score after every answer and show it.

## Format B — batched numbered round

For the first response and follow-ups, put every important question the person can answer **right now** in one message, instead of drip-feeding.

- **Lead** with one or two lines of purpose and any recommendation, then the questions, grouped under topic headings.
- **Numbered answer template** (1, 1a, 1b…). Elements answerable in one short sentence may share a number; give each its own short label. Policies needing explanation get their own number — don't bury complex rules in one paragraph.
- **Defer dependent questions.** If the answer to Q3 changes whether Q4 matters, who it concerns, or its options, ask Q4 after Q3 is answered.
- **Each question names the decision it changes.** Distinguish *alternatives for one decision* (pick one) from *coexisting elements* (multi-select or individual answers) and say which it is. A recommended bundle must never silently settle an element nobody answered.
- **Always allow "unknown" or "recommend for me."** For choices, give your recommendation, why, and how the alternatives differ; if a key fact is missing, make the recommendation conditional on it.
- **Partial answers update only what was answered.** Never extend one answer to its siblings, and an answer about one direction of a transition doesn't settle the reverse. Don't re-split a clear answer just to force the numbering.
- **Don't reopen settled items** without new evidence. Before turning a "TBD" into a question, check it isn't already decided elsewhere, deferred to a later stage, or merely an unrun verification.
- Keep each independently verifiable obligation under its own ID, even if one answer settles several.

## Format C — frontier rounds

Treat the interview as a **design tree**: each decision branches into the decisions that depend on it. The **frontier** is every decision whose prerequisites are already settled. Each round, ask the whole frontier at once (batches of up to ~4, each with your recommended answer), then recompute: settled answers push the frontier outward. Facts are never frontier questions — go look them up. A question that depends on another open one waits for a later round. **Done when the frontier is empty**: every branch visited and nothing left silently assumed.

## Scoring clarity (optional, recommended for larger or riskier projects)

Show the person a running score so the process is transparent. Score each dimension 0.0–1.0 from the transcript, with a one-sentence justification and the remaining gap:

| Dimension | Question it answers | Weight (greenfield) | Weight (existing system) |
|---|---|---|---|
| Goal | Can you state the objective in one sentence without qualifiers, and name the key entities and relationships? | 40% | 35% |
| Constraints | Are boundaries, limitations, and non-goals clear? | 30% | 25% |
| Success criteria | Could you write a test that proves it works? | 30% | 25% |
| Context | Do you understand the existing system well enough to change it safely? | — | 15% |

`ambiguity = 1 − Σ(weight × score)`; confidence ≈ `1 − ambiguity`. For large systems also keep the finer dimensions from `confidence-interview.md` (flows, hidden rules, NFRs, architecture decisions, priorities, risks) as per-component checks that must clear before you stop.

Thresholds: a sensible default is ambiguity ≤ 0.20 (80% clear); use ≤ 0.10 for regulated or safety-related work. If the person asks for "98%", honor it as ambiguity ≤ 0.02 and say plainly that the last few points cost many questions and that scores are structured judgment, not measurement. Don't present false precision, and don't inflate a score to end the interview. Score the way you'd score for a reviewer: keep the rubric constant across rounds.

| Ambiguity | Reading | Action |
|---|---|---|
| ≤ 0.10 | Crystal clear | Proceed |
| ≤ threshold | Clear enough | Proceed |
| Slightly above | Minor gaps | Keep going on the weakest dimension |
| Moderate | Significant gaps | Focus on the weakest component/dimension |
| High / extreme | Core concept unclear | Reframe (Ontologist move below) |

Report each round briefly: a table of dimension, score, weight, and gap; the ambiguity percentage; the next target and why.

## Track the core entities

Each round, list the key nouns and how they relate. If entity names or boundaries keep shifting, the concept isn't stable yet — stop collecting features and ask what the core thing *is*. Convergence signal: most entities carry over from the last round (renames count as stable). Show your matching if the person might disagree with it.

## Challenge moves (use each once)

Inject these after the interview has run a few rounds, to test the framing rather than just fill gaps:

- **Contrarian (≈ round 4+):** "What if the opposite were true? What if this constraint doesn't actually exist?" — tests whether the framing is real or habitual.
- **Simplifier (≈ round 6+):** "What's the simplest version that would still be valuable? Which constraints are necessary versus assumed?"
- **Ontologist (≈ round 8+, if still unclear):** "What *is* this, really? Of these entities, which is the core and which are supporting?"

## Stopping rules

- **Early exit** is allowed from about round 3 if the person asks; state the remaining ambiguity and list the open items as assumptions.
- **Soft check** at around 10 rounds: offer to continue or proceed.
- **Hard cap** around 20 rounds: proceed with what's known and note the risk.
- **Stall** (score within ±0.05 for three rounds): switch format or use a challenge move.
- **All dimensions ≥ 0.9:** you may stop early.
- **"Stop"/"cancel":** stop immediately and keep the state so it can resume.

## Hand off, don't barge ahead

When the threshold is met, write the spec (`templates/interview-spec.md`), mark it **pending approval**, and present the next options. Don't start building, editing files, or invoking other tools until the person explicitly chooses a path. Proposals become requirements only by the person's selection; silence is not approval.

## Common pitfalls

- **Interrogation without synthesis** — every few rounds, summarize what you now understand and let them correct it.
- **Asking what you could look up** — wastes the person's attention and their trust.
- **Scoring theatre** — a number with no reasoning behind it; always give the gap.
- **Overfitting to the loudest component** — the topology gate exists for this.
- **Never ending** — thresholds and caps exist so clarification doesn't become procrastination.
