# Acceptance Criteria — {Story/Requirement ID}: {Title}

Each scenario should be independently testable. Cover the happy path AND at least one failure/edge scenario per requirement — a requirement without a failure-path scenario is likely incomplete.

## Scenario 1: {Happy path}
**Given** {precondition}
**When** {action}
**Then** {expected result}

## Scenario 2: {Edge / failure case}
**Given** {precondition}
**When** {action}
**Then** {expected result}

## Scenario 3: {Additional edge case as needed}

## Non-Functional Acceptance (if applicable)
- Performance: {}
- Security: {}

## Alternative format: AC with verification and prohibited side effects

For higher-risk or hand-off work, add what must **not** happen and how it will be verified (full template: `acceptance-brief.md`):

```
AC-001: {observable behavior}
- Scenario: {starting condition}
- Action: {single trigger}
- Expected: {observable result}
- Must not: {prohibited side effect}
- Verification: {test / manual review / accessibility / security / stakeholder acceptance}
- Priority: Required | Important | Optional
```

A criterion like "the export works correctly and is secure" fails: nothing is observable, there is no trigger, no expected result, and no verification method. Two people should agree on whether a criterion was met.
