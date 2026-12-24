# Decision Table — {Decision / Rule Set Name}

Use when two or more conditions combine to produce an outcome. List every condition and action, put each rule in a column, then check completeness.

**Conditions (inputs):** list each with its allowed values.
**Actions (outputs):** list each possible outcome.

| | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|
| **Condition A** (Y/N) | Y | Y | N | N | N |
| **Condition B** (Y/N) | Y | N | Y | N | N |
| **Condition C** (Y/N) | — | — | — | Y | N |
| **Action 1** | X | | X | | |
| **Action 2** | | X | | X | |
| **Action 3** | | | | | X |

`—` means "don't care" (the outcome doesn't depend on this condition for that rule).

## Completeness and consistency checks

- [ ] With *n* binary conditions, all 2ⁿ combinations are covered (expand any "—" columns to verify)
- [ ] No two columns cover the same combination with different actions (conflict)
- [ ] Every action appears in at least one rule
- [ ] Every rule is traced to a business rule ID (`business-rule-catalogue.md`)
- [ ] Rules that collapse together have been merged

## Resulting requirements

Write each rule as an EARS statement, e.g. *IF order total exceeds 500 AND the customer is new THEN the system SHALL route the order for manager approval.*
