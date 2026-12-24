# Requirement Rewrites: Before → After

Worked examples of the most common defects, each fixed the way this skill fixes it. Use as a pattern reference when reviewing or improving requirements.

| # | Before (defective) | Defect | After | Pattern |
|---|---|---|---|---|
| 1 | The system shall generate appropriate reports. | Ambiguity ("appropriate"), no trigger | WHEN the manager selects "Monthly Inventory Report" THEN the system SHALL generate a PDF listing all items by storage location with name, code, quantity, and expiry date, sorted by expiry date ascending. | Event-driven, concrete output |
| 2 | The system shall validate the code, display the data sheet link, and log the access. | Compound (three requirements) | (a) WHEN a user submits an item code THEN the system SHALL validate it against the catalog. (b) WHEN a code is valid THEN the system SHALL display the data sheet link. (c) The system SHALL log every code lookup with user and timestamp. | Split; one testable behavior each |
| 3 | The system shall use PostgreSQL to store records. | Design masquerading as a requirement | The system SHALL persistently store all item records. *(If PostgreSQL is a real constraint, record it under Constraints with its source.)* | Ubiquitous; constraint recorded separately |
| 4 | The system shall be reliable. | Untestable aspiration | The system SHALL achieve 99.5% availability, measured monthly (≈3.6 hours of downtime per month). *Planguage block: Scale, Meter, Must, Plan.* | NFR with scale and meter |
| 5 | The system shall not allow unauthorized access. | Negative hole, too broad | WHILE a user lacks the Inventory Viewer role, the system SHALL withhold item quantities from every screen and API response. | State-driven, specific prohibition |
| 6 | The system should display an error message. | Missing trigger and weak verb | IF the scanner cannot read a label THEN the system SHALL display "Label unreadable — enter the code manually" and show the manual entry field. | Unwanted-behavior pattern |
| 7 | Search must be fast and user-friendly. | Two vague adjectives, two concerns | WHEN a user submits a search THEN the system SHALL render first results within 1.5 s at P95 under 500 concurrent users. / WHEN a first-time user is asked to find an item THEN 90% SHALL complete the task unaided within 2 minutes (usability test). | Fit criteria for each |
| 8 | Orders are approved by managers. | Passive voice, no actor, no threshold | IF an order total exceeds $500 THEN the system SHALL route the order to a user with the Manager role and SHALL NOT process it until approval is recorded. *(Business rule BR-007: orders over $500 require manager approval.)* | Rule separated from requirement |
| 9 | The system shall support all common file types. | Open-ended ("common"), "support" says nothing | The system SHALL accept PDF, DOCX, XLSX, PNG, and JPG files up to 10 MB and reject all other types with an "unsupported format" message listing the allowed types. | Enumerate; state the limit |
| 10 | The system shall be faster than the old one. | Comparative with no baseline | Baseline: old system averages 4.2 s for a catalog search. The system SHALL return catalog search results within 2 s at P95. | State baseline and target |

## What to do when you can't fill in the "After"

If a number or rule isn't known (say, the real availability target in #4), don't guess. Write the structure, mark the value `[TBD — needs input from the service owner]`, record it as an open question, and say how to get it (benchmark the current system, check the contract, ask who is hurt at what threshold).
