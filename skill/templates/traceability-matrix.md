# Traceability Matrix — {Project Name}

| Business Goal | Business Req. | Functional Req. | Acceptance Criteria | Test Case | Status |
|-----------------|-----------------|--------------------|------------------------|-----------|--------|
| G-01 | BR-001 | FR-001 | AC-001 | TC-001 | |

Update this whenever a requirement changes, is added, or is removed — a requirement with no downstream link (Acceptance Criteria / Test Case) is not yet finished, and a row with no upstream Business Goal is worth questioning ("why does this requirement exist?").

## Coverage checks (run at each milestone)

- Forward: every business goal has at least one requirement; every requirement has at least one test case.
- Backward: every requirement traces to a goal; every test case traces to a requirement (no orphan tests).
- Lateral: note requirement-to-requirement dependencies so impact analysis can follow them.
- **Coverage** = requirements with traces ÷ total requirements (target 100% both directions). Name an owner for keeping the links current.

Tiers: *minimum* goal ↔ requirement ↔ test · *standard* adds user requirements (stories/use cases) · *full* adds design elements and code.
