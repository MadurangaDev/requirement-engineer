# Domain Language (Ubiquitous Language)

Inconsistent terms create phantom requirements: if one document says "image feed," another "feed items," and a third "posts," readers wonder whether those are three things or one. Use one word per concept, everywhere.

## Rules

- **The canonical term is the domain experts' word**, not the team's preference or the implementation's name. If the business says "claim," the spec and code say "claim," not "ticket" or "request."
- **One concept, one term; one term, one concept.** Avoid synonyms (confusing) and overloaded words (also confusing — "account" meaning both a login and a billing entity).
- **Fix terms in every artifact at once.** When a term changes, rename it in stories, use cases, models, contracts, diagrams, tests, and the glossary together.
- **Define a term the first time it matters.** Add it to `templates/glossary.md` with its source and, where it has rules, link the business rule (`templates/business-rule-catalogue.md`).

## Renaming pattern

1. Find the divergence (two words for one thing, or one word for two).
2. Ask the domain expert which word they use and what exactly it means.
3. Pick the canonical term; record rejected synonyms in the glossary as "also called… (don't use)".
4. Replace it everywhere (search the whole spec set, not just the current file).
5. Re-read each artifact aloud: does it sound like the business, or like the codebase?

## Alignment checklist

- [ ] Every domain noun in the specs appears in the glossary with one definition
- [ ] The same term is used in stories, use cases, models, contracts, and diagrams
- [ ] Terms match what stakeholders actually say
- [ ] No term has two meanings; no concept has two names
- [ ] Data-dictionary field names agree with glossary terms

## Misalignment signals

- Stakeholders ask "is that the same as…?" while reading the spec
- Developers invent a private name for a concept
- Tests use different vocabulary than requirements
- The same bug report is described three ways
- A term is defined by itself ("A premium customer is a customer with premium status")
