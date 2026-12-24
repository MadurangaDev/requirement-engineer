# Prioritization

Not all requirements are equal, and "everything is Must" is the most common failure. Pick a method that fits the situation, apply it with the stakeholders who own the trade-offs, and record the rationale.

## Choosing a method

| Situation | Method |
|---|---|
| Quick triage, small set, one decision-maker | **MoSCoW** |
| Many requirements, need defensible numbers, cost/risk matter | **Value / cost / risk scoring** |
| Stakeholders each have a budget to spend | **$100 (hundred-dollar) test** |
| Small set, need a strict order | **Pairwise comparison** |
| Understanding delight vs. expectation | **Kano** |
| Agile backlog with cost-of-delay data | **WSJF** |

## MoSCoW

- **Must** — release is not viable without it (legal, safety, core value)
- **Should** — important, painful to omit, but a workaround exists
- **Could** — nice to have; first to drop under pressure
- **Won't (this time)** — explicitly out for this release; recorded so it isn't re-litigated

**The 60/20/20 rule:** within a fixed timebox, aim for Must ≤ ~60% of estimated effort, Should ≈ 20%, Could ≈ 20%, Won't 0%. The slack is a deliberate buffer: if things go wrong, Shoulds and Coulds are dropped without failing the delivery. MoSCoW needs effort estimates — without them it's just labeling.

**Must-have litmus test.** Something is a Must only if the release is *useless* without it (not merely inconvenient), no workaround exists (even a manual or temporary one), it's required by law, contract, or safety, and the project shouldn't go live without it. If a workaround exists, it's Should at most.

MoSCoW struggles when stakeholders insist everything is Must (switch to value/cost/risk scoring), when you need a strict 1…N ordering, or when interdependencies don't fit four buckets. "Won't" is not a dumping ground: it means *explicitly excluded this timebox, with a recorded reason*, not "we never got to it."

Guideline: if more than roughly 60% of the effort is Must, there's no room to absorb surprises. Challenge each Must with "what happens if this ships a release later?" Define the time frame — "Won't" means *this release*, not *never*.

## Value / cost / risk scoring

Score each requirement on relative scales (e.g. 1–9) by the right people:

- **Benefit** — value delivered if included
- **Penalty** — damage if omitted (compliance fines, lost customers)
- **Cost** — relative implementation effort
- **Risk** — technical or schedule uncertainty

```
Value    = (Benefit × benefit weight) + (Penalty × penalty weight)
Priority = Value% / ((Cost% × cost weight) + (Risk% × risk weight))
```

where each % is the item's share of the column total. Sort descending; review the order for sanity rather than treating it as gospel. Template: `templates/prioritization-matrix.md`. Benefit and penalty come from business stakeholders, cost and risk from the builders — don't let one group score all four.

## Process notes

- Prioritize at the right level (features, then requirements within a feature), not one flat list.
- Account for **dependencies**: a Should that blocks three Musts is effectively a Must.
- Re-prioritize when scope, cost estimates, or deadlines change, and log the change.
- Record *why* — "Must: required by regulation X, deadline Y" survives staff turnover; a bare "Must" doesn't.

## Common pitfalls

- **Everything is high priority** — force trade-offs ("if you could only ship five, which?").
- **Priority by volume** — the loudest stakeholder wins; use a structured method.
- **Scoring cost without engineers** — guesses harden into commitments.
- **Static priorities** — a one-time exercise decays within weeks.
- **Ignoring risk** — a high-value but risky item may need a spike or prototype first.
