# Data Dictionary — {Project Name}

Define every data element once. Terms used in requirements should resolve to an entry here or in the glossary.

| Element | Description | Type / format | Allowed values / range | Required? | Validation rule | Owner | Retention / privacy class |
|---------|-------------|---------------|------------------------|-----------|-----------------|-------|----------------------------|
| order_total | Sum of line items before tax | Decimal(10,2), currency | ≥ 0.00 | Yes | Equals sum of line totals | Finance | 7 years / internal |

## Composite structures

```
Customer = ID + Name + {Email} + [Phone] + Address
Address  = Line1 + [Line2] + City + PostalCode + Country
```

Notation: `+` and, `{ }` one or more, `[ ]` optional, `( | )` choose one.

## Entity CRUD summary

| Entity | Created by | Read by | Updated by | Deleted by | Notes (retention, audit) |
|--------|-----------|---------|-----------|-----------|---------------------------|
| Order | Customer | Customer, Support | Support (limited) | — (archived only) | Keep 7 years |

Blank cells are open questions: who creates it, and who can correct or remove it?
