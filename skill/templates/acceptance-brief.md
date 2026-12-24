# Acceptance Brief — {Change Name}

*Use the **Quick Capture** subset (Goal, Scope, Assumptions, 3–7 criteria) for a clear, low- or moderate-risk change. Use the **Full Brief** for ambiguous, cross-system, security-sensitive, data-changing, migration, compliance, or costly work, or when handing off to another person or agent.*

**Status:** Draft / Approved / Implemented / Verified · **Revision:** 1 · **Prepared for:** {person/team/agent}
**Approval required before risky work:** Yes / No — {reason}

## Revision Log
| Rev | Date | Changed criteria | Reason |
|-----|------|------------------|--------|
| 1 | | — | Initial draft |

## Goal
{One sentence describing the observable outcome — not an implementation choice.}

## Scope
**In scope:** {behavior this change must deliver}
**Out of scope:** {tempting adjacent work explicitly excluded}

## Context
**Discovered facts** (technical; verified from the repository, schemas, or artifacts): {how the system behaves today, conventions, contracts}
**Product / business constraints** (supplied by the person or an authoritative document — never inferred from code): {business rules, compliance and SLA obligations, retention policy, priorities, target users — or "none supplied yet"}
**Assumptions** (unverified — to confirm): {}
**Dependencies and constraints:** {}

## Risk Review (include only rows that apply)
| Risk area | Applies? | Required handling |
|-----------|----------|-------------------|
| Security / privacy | | redaction, authorization, review |
| Persistent data / migration | | compatibility, backup, rollback |
| External effects / cost | | sandbox, test environment, authorization |
| Compatibility / API | | contract to preserve or version |
| UX / accessibility | | manual or automated evidence |
| Failure recovery · idempotency · concurrency · performance | | |

## Acceptance Criteria

### AC-001: {observable behavior}
- **Scenario:** {starting condition}
- **Action:** {single trigger}
- **Expected:** {observable result}
- **Must not:** {prohibited side effect, if meaningful}
- **Verification:** {automated test / integration check / manual UX review / accessibility check / security review / operational check / stakeholder acceptance — and the intended evidence}
- **Environment / safety:** {constraints when verification could touch data, services, cost, or secrets}
- **Priority:** Required / Important / Optional

### Boundary categories to consider (include only those that apply)
| Category | Include when | Typical evidence |
|----------|--------------|------------------|
| Happy path | New or changed user-visible behavior | Successful workflow or state change |
| Validation | The change accepts input | Malformed and boundary values rejected without side effects |
| Authorization / privacy | Data or actions have access boundaries | Access denied; nothing sensitive disclosed |
| Persistence / migration | Stored data or schemas change | Old data still readable; migration and rollback behave |
| Compatibility | Public APIs, files, events, or clients might break | Existing contract or fixture still valid |
| Failure recovery | Network, service, or async failure is possible | No partial state; clear retry or degraded behavior |
| Idempotency / concurrency | Repeats or simultaneous writes are plausible | No duplicate side effect; valid final state |
| Performance | A threshold matters | Defined measurement conditions and numbers |
| UX / accessibility | A person interacts with the result | Keyboard use, feedback, error recovery, manual review |

## Blocking Decisions
- [ ] {Only decisions that prevent safe or correct progress: material security exposure, data loss, irreversible migration, API/contract breakage, meaningful cost, destructive external action. Preferences are not blockers.}

## Verification Plan
| Criterion | Verification evidence | Status |
|-----------|----------------------|--------|
| AC-001 | | Pending |

## Rules for this brief
- No real secrets, credentials, personal data, or production payloads in criteria, fixtures, or examples — use synthetic or redacted values.
- No destructive tests, migrations, load tests, or paid external calls without explicit authorization and a safe environment.
- Automated tests are evidence, not truth; use manual review where automation can't establish the outcome.
- If a criterion can't be met because of a constraint found later, don't drop or work around it silently: mark it `[revised]`, state the constraint, adjust scope or verification, bump the revision, and re-present only the changed criteria.

## Pass / fail check (all must be yes)
- [ ] Every Required criterion has a scenario, an observable result, and a named verification method
- [ ] Vague words ("correct," "secure," "fast," "robust") are replaced by observable evidence or marked as human judgment
- [ ] Business constraints are listed as supplied or assumed — none silently inferred from code
- [ ] Scope is explicit, with out-of-scope items named
- [ ] Blocking decisions are limited to safety or correctness, not preferences
