# Confidence-Driven Interview

Triggered by requests like *"interview me until you're confident about what I want,"* *"grill me on this before we start,"* or any explicit request to be interviewed rather than to just answer a question and move on. This is a distinct mode from a normal clarifying question — the difference is persistence toward a stated confidence level, and a specific hunt for the gap between what someone says they want and what they actually want.

## The core mechanic

Don't ask a question, get an answer, and move to specification. Instead:

1. After every answer, internally re-assess confidence (0–100%) across the dimensions below.
2. Ask the single question that targets the **lowest-confidence dimension** — not the next item on a checklist.
3. State your current confidence and *what's driving it down* periodically, out loud, so the process is transparent rather than a hidden gate: *"Around 70% right now — the two things holding it back are how you want conflicting edits resolved, and whether this needs to work offline."*
4. Keep going until you either hit the stated threshold (default: treat "98%" as "I could write the spec right now and defend every section if challenged") or you and the user agree remaining uncertainty is acceptable to proceed with as flagged assumptions.
5. Don't pad the interview once genuinely confident — stopping at real 95% beats manufacturing questions to hit an arbitrary number. The threshold is a discipline against stopping too early, not a quota.

## Confidence dimensions to track

Rate each separately rather than one blended number — a project can be 95% clear on the problem and 40% clear on failure behavior, and blending hides that.

- **Problem/goal** — do you understand *why* this exists, not just what was asked for?
- **Scope boundaries** — what's explicitly out, not just what's in?
- **User roles & flows** — every actor, including ones mentioned only in passing?
- **Hidden requirements** — business rules, edge cases, exceptions not yet stated (cross-reference `references/narrative-elicitation.md` if the user is describing a process)
- **Non-functional constraints** — performance, security, compliance, scale expectations
- **Architecture-relevant decisions** — data ownership, integration points, things expensive to change later if guessed wrong
- **Priorities & tradeoffs** — what gets sacrificed under pressure, and who decides
- **Risks** — what could invalidate the whole approach

## Hunting the "actually want" vs. "think I should want" gap

This is the part a generic clarifying-question loop misses. Watch for:

- **Buzzword or best-practice answers given reflexively.** If someone says "yeah, it should be scalable to millions of users" for a tool three people will use internally, don't just record it — ask what happens if it's built for 50 users and that assumption is wrong. Often the honest answer is "that's fine, we're nowhere near that," and the real requirement was much smaller.
- **Hedged language** ("I guess we'd probably want...", "it'd be nice if...") — these often signal a should-want, not a want. Follow up with something concrete: "if that feature didn't exist at all, would it actually block you, or just feel incomplete?"
- **Copied patterns from other products** ("like how Stripe does it") — ask what specifically about that pattern matters to them, rather than assuming the whole pattern transfers. Often it's one property (e.g. "the checkout doesn't reload the page") not the entire architecture.
- **Answers that contradict earlier, more specific answers.** A general aspirational statement ("security is critical") sitting next to a specific detail that undercuts it ("but let's just store passwords in plaintext for now, we'll fix it later") is a real signal worth naming directly rather than averaging out.

When you catch one of these, don't silently accept either version — surface it: *"Earlier you said X in general terms, but the specific example you gave suggests Y. Which one is actually true for this project?"*

## Interaction shape

- One question at a time, or a small tightly-grouped set — this is a conversation, not a form. See `ask_user_input_v0`-style single-question discipline, but note this mode is explicitly allowed to run for many turns, unlike the normal "ask at most one clarifying question then proceed" default.
- Don't front-load a giant list of every dimension above — that recreates the questionnaire this technique is meant to avoid. Let each answer determine the next question.
- If the user's answers reveal the project is much smaller/simpler than the opening description implied, say so — collapsing scope honestly is as valuable as expanding it.

## Output at the end

Once confidence is stated as sufficient, summarize what's now known, organized by the dimensions above, explicitly labeling anything that's still an assumption (per the Knowledge States in `references/reasoning-framework.md`) rather than confirmed. This summary becomes the input to Stage 1 (Context Discovery) or directly to whichever deliverable was the actual goal — the interview isn't the deliverable, it's what makes the deliverable trustworthy.

## Answer-options protocol

Typing is the biggest cost to the person being interviewed, so lower it:

- When a question has common answers, offer 2–4 likely options as a numbered list plus "something else" — the person can reply with a number or a short phrase. Make options mutually exclusive and concrete; never invent exotic ones just to fill the list. Use a multi-select form when several can be true at once.
- Where a tappable-choice tool exists (e.g. `ask_user_input_v0`), prefer it for preference-style questions; use prose for open "walk me through it" questions where options would steer the answer.
- You may batch 2–3 *closely related* questions in one turn; don't batch unrelated ones.
- Options are for convenience, not suggestion: for the "actually want vs. think I should want" probes, avoid offering the polished best-practice answer as the first option, which invites reflexive agreement.

## Gate before documents

Don't generate formal deliverables (BRD, SRS, PRD, FRD) while any must-have dimension is below the stated threshold. Either keep interviewing, or produce the document with an explicit Open Questions section and a note that it's draft-level. If the user asks to proceed anyway, do — and label every unconfirmed item as Hypothesized/Observed (see `reasoning-framework.md`) rather than presenting it as settled.

## Probe past behavior, not preferences

The fastest way to separate "actually want" from "think I should want" is to move from hypotheticals to history. Instead of "Would you want audit logging?", ask "Tell me about the last time something changed and nobody knew who did it." A strong, specific story means a real requirement; no story at all usually means a should-want (and a candidate for the Wish list or Won't-this-release, not a Must). See the table in `elicitation-techniques.md`.

Useful closers once confidence is high: "What haven't I asked that I should have?" and "How sure are you about what you told me — which answers would you want to double-check?" Treat the second answer as a list of items to downgrade to Observed.

## Formats, scoring, and unsticking

`interview-modes.md` has the three interview formats (one-at-a-time, batched numbered round, frontier/design-tree), the Round 0 topology gate that keeps you from overfitting to the loudest component, an optional clarity-scoring rubric, challenge moves (contrarian, simplifier, ontologist), and stopping rules. Use `clarifying-questions.md` for the ticket teardown and question bank, and `templates/interview-spec.md` for the output.

## Ask for a real example — and keep it in proportion

Where relevant, ask for an actual incident ("tell me about a time this went wrong"), briefly saying why: it reveals when the problem occurs and how it gets handled. Work with what they remember; don't require the exact cause or culprit. If there's no real example, use the normal workflow or a clearly labelled hypothetical. Separate real facts from guesses and hypotheticals, and **don't generalize one incident into policy for every case**.
