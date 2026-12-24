# Business Rule Catalogue — {Project Name}

Business rules are policies and constraints that exist independently of the software ("Refunds are allowed within 30 days"). Keep them here, separate from functional requirements ("The system SHALL reject refund requests after 30 days"), and link each requirement to the rule it enforces. Rules usually have an owner outside the project team.

| ID | Name | Rule statement | Type | Source / authority | Rationale | Owner | Volatility | Effective date | Enforced by (requirement IDs) | Used in (use cases) | Status |
|----|------|----------------|------|--------------------|-----------|-------|------------|----------------|-------------------------------|---------------------|--------|
| BR-001 | | | Fact / Constraint / Action enabler / Inference / Computation | | | | Stable / Annual / Frequent | | FR-0xx | UC-0x | Proposed / Approved |

**Rule types:** *Fact* (a true statement about the business), *Constraint* (restricts behavior — "must/must not"), *Action enabler* (if condition then action), *Inference* (if X then conclude Y), *Computation* (a formula — state it exactly, including rounding).

**Per rule, also confirm:** who can change it and how often it changes (volatility), whether it varies by region/customer/product, and what happens on exceptions or overrides (and who may override).

**Validate each rule:** stated precisely · authoritative source · no conflict with other rules · stakeholders agree · volatility realistic. Every rule traces forward to at least one requirement, and every requirement that enforces a rule traces back to it, so when a rule changes you know exactly which requirements to update.
