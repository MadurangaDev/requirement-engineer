# Feature Requirements: {Feature Name}

*Fast-path template — use this instead of the full BRD→SRS→FRD chain when the ask is "capture requirements for this one feature," not a full engagement. See SKILL.md routing.*

## Overview
{What this feature is and why it matters, in 2-3 sentences}

## User Roles
- {Role}: {description}

## Requirements

Give every requirement a stable ID (FR-001, NFR-001); never renumber. Verification is test, inspection, analysis or demonstration.

### {Capability name}
**User Story:** As a {role}, I want {capability}, so that {benefit}
**Goal it serves:** {G-ID or one-line goal} · **Source:** {who or what}

| ID | Requirement (EARS, see `references/ears-format.md`) | Priority | Verification |
|----|------------------------------------------------------|----------|--------------|
| FR-001 | WHEN {event}, the system SHALL {response}. | Must | Test: {what proves it} |
| FR-002 | IF {unwanted condition}, THEN the system SHALL {response}. | Must | Test: {} |
| FR-003 | WHILE {state}, the system SHALL {behavior}. | Should | Test: {} |

**Edge Cases:**
- {Edge case and the requirement ID that handles it; see edge case patterns in ears-format.md}

{Repeat per capability, continuing the ID sequence.}

## Key Constraints
{Inline domain-specific numbers/limits that make requirements concrete and easy to reference — e.g. "Max File Size: 10MB," "Minimum Search Length: 2 characters," "Supported Types: PDF, PNG, JPG." Not every feature needs this section, but if requirements above reference a specific limit, state it here once rather than repeating the number in prose each time.}

## Non-Functional Requirements
| ID | Category | Requirement (with number or `[TBD]`) | Priority | Verification |
|----|----------|---------------------------------------|----------|--------------|
| NFR-001 | Performance | | | |
| NFR-002 | Security | | | |
| NFR-003 | Accessibility | | | |

## Validation
Run the quality checklist in `references/review-and-validation.md` before calling this done.

## Out of Scope
- {Explicitly excluded from this feature}

## Open Questions
- {Anything unresolved — don't paper over it}

## Next Steps
1. Review with stakeholders for accuracy
2. Get explicit approval before design work starts
3. Use as the foundation for acceptance testing (`definition-of-done.md`)
