# Prioritization Matrix — {Release / Scope}

Relative scores 1–9. Benefit and penalty come from business stakeholders; cost and risk from the delivery team. Weights default to 1; adjust and record why.

**Weights:** benefit = {1} · penalty = {1} · cost = {1} · risk = {1}

| ID | Requirement | Benefit | Penalty | Value (B×wB + P×wP) | Value % | Cost | Cost % | Risk | Risk % | Priority (Value% ÷ (Cost%×wC + Risk%×wR)) | Rank |
|----|-------------|---------|---------|----------------------|---------|------|--------|------|--------|------------------------------------------|------|
| FR-001 | | | | | | | | | | | |

**Totals row:** sum Value, Cost, and Risk so each % is the item's share of its column.

## Sanity check

- [ ] Do the top items look right to the stakeholders? If not, which score is off?
- [ ] Dependencies reviewed (a low-ranked item that blocks a high-ranked one moves up)
- [ ] Anything with high risk flagged for a prototype/spike first
- [ ] Rationale recorded for overrides of the computed rank

## MoSCoW mapping (optional)

| Must | Should | Could | Won't (this release) |
|------|--------|-------|----------------------|
| | | | |
