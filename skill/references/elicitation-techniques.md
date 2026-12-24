# Elicitation Techniques and How to Choose

Stage 6 says "don't rely on a single technique." This file says which ones, when, and how to run them. For persistent interviewing see `confidence-interview.md`; for mining a described workflow see `narrative-elicitation.md`.

## Choosing a technique

| Situation | Best fit | Why |
|---|---|---|
| A few knowledgeable stakeholders, need depth | Interviews | Probe, follow tangents, build trust |
| Conflicting views or need quick consensus | Facilitated workshop | Resolve disagreements in the room |
| Users can't articulate what they do (tacit knowledge) | Observation / job shadowing | Reveals workarounds nobody mentions |
| Many users, geographically spread | Questionnaire / survey | Breadth; validate hypotheses from interviews |
| An old system or paper process exists | Document and system analysis | Hidden rules live in forms, reports, code, support tickets |
| Unclear UI or novel concept | Prototype (paper → clickable) | People react better than they imagine |
| Competing products exist | Competitor analysis | Reveals expectations and gaps |
| Complex goals and exceptions | Use-case / scenario walkthrough | Surfaces alternate and failure flows |

Combine at least two: one to discover (interview, observation), one to confirm (questionnaire, prototype, workshop).

## Interview question progression

1. **Context-free opening** — "What problem are you trying to solve? Who is affected? What would a good solution look like?"
2. **Process questions** — "Walk me through the last time you did this." (Concrete episodes beat generalities.)
3. **Exception probes** — "What goes wrong? What's the strangest case you've seen? What do you do when X isn't available?"
4. **Constraint probes** — "Who has to approve? What rules or regulations apply? What can't change?"
5. **Closers** — "What haven't I asked that I should have? Who else should I talk to?"

Habits: ask open questions first, closed ones to confirm; repeat back what you heard; ask "why" until you reach a goal, not a feature; never ask leading questions ("You'd want X, right?").

## Facilitated workshops

Define the goal and scope beforehand, invite decision-makers plus the people who do the work, assign a neutral facilitator, a scribe, and a timekeeper, and keep a visible "parking lot" for off-topic items. Output: agreed list of requirements/decisions plus open issues with owners.

## Observation

Watch real work, ideally in the real environment. Note the workarounds (sticky notes, spreadsheets beside the system), interruptions, and handoffs. Then ask about what you saw. Every workaround is a requirement the current system failed to meet.

## Questionnaires

Use after interviews so questions are informed. Mix closed (rating, multiple choice) with a few open ones; avoid double-barrelled questions; randomize or balance option order; pilot with two or three people first.

## Document and system analysis

Read forms, reports, policies, support tickets, error logs, and old specs. Treat each as *Observed*, not *Verified* — documents go stale. The most valuable find is a rule the system enforces that nobody remembers deciding.

## Prototyping

Pick fidelity by the risk: paper/wireframe for flow and content, clickable mock for interaction, working spike for technical feasibility. Decide up front whether it's throwaway or evolutionary; throwaway is safer for requirements work.

## Capturing results

Log each finding with: statement, source (who/what), technique, date, knowledge state (Observed/Verified), and follow-up questions. Unattributed findings are unverified.

## Common pitfalls

- **One loud stakeholder** — quiet user classes get missed; deliberately seek them out.
- **Solution talk** — "we need a dropdown" is a design; ask what the user is trying to do.
- **Assuming you know the domain** — restate terms in their language and add them to the glossary.
- **Elicit-once** — requirements emerge as understanding grows; plan follow-up sessions.
- **Skipping negative users** — ask about misuse, fraud, and error, not just goals.

## Three kinds of interview question

1. **Context-free** (the big picture, early on): "Who will use this? What problems does the current process have? What would a successful solution look like? Any constraints I should know about?"
2. **Context-specific** (the details, once the picture is clear): "Walk me through what happens when X arrives. What do you record? What happens when it expires or fails inspection?"
3. **Meta-questions** (checking the interview itself): "What should I have asked but didn't? Who else should I talk to? What documents should I read? How confident are you in what you told me today?"

Roughly: a tenth of the time on the first kind, most on the second, a closing slice on the third.

## Ask about the past, not hypotheticals (the "Mom Test")

People agree with leading questions and are poor predictors of their own future behavior. Ask what they actually did.

| Hypothetical (weak) | Past behavior (strong) |
|---|---|
| "Would you use a barcode scanner for intake?" | "How do you record a shipment when it arrives today?" |
| "Would an alert system help?" | "Tell me about the last time something expired before anyone noticed." |
| "Would you like automated reports?" | "How do you build the monthly report now?" |

If the stakeholder has never struggled with the problem, the feature may not be necessary.

## Listen for requirement signals

Tag notes as you go: **[PAIN]** ("the worst part is…"), **[WORKAROUND]** ("what I do instead is…"), **[FREQ]** ("every day"), **[IMPACT]** ("when it fails we lose…"), **[WISH]** ("I wish it could…"). Pains and workarounds are the strongest requirement candidates; frequency and impact feed prioritization; wishes need validating against past behavior before they become requirements. Paraphrase back what you heard ("so you check expiry dates by hand each Friday?") and pause after answers — people often add the important detail in the silence.

## Selection factors (extends the table above)

Besides access, information type, and number of stakeholders, weigh the **project phase** (discovery vs. elaboration vs. validation), **domain complexity** (novel domains need more observation and prototyping), and **organizational culture** (in hierarchical cultures people won't speak candidly in groups — prefer one-on-ones; in distributed teams prefer asynchronous techniques). Common effective combinations:

- Interviews + document analysis — the usual starting pair
- Workshops + prototyping — collaborative, UI-heavy products
- Observation + interviews — when users can't articulate their needs
- Limited user access: observation first (maximize scarce time), then targeted interviews, plus document analysis to compensate
- Business rules: document analysis first, domain-expert interviews to resolve ambiguities, then a decision table to test the rule combinations

Other techniques worth naming: **interface analysis** (inspect connected systems and data exchanges to find interface requirements) and **focus groups** (6–10 representative users, for market-facing products where preferences matter).

## More interview anti-patterns

- **The solution interview** — describing the system and asking if they like it. That's a demo, not elicitation.
- **The interrogation** — rapid-fire questions with no listening.
- **The wish-list collector** — "What features do you want?" yields a laundry list with no priorities or rationale.
- **No close** — end by summarizing the top 3–5 things you heard, asking the meta-questions, and agreeing when they'll see the written summary (ideally within a day or two).

## Prototype to validate a requirement

Some requirements can't be settled by talking: "list or grid?", "is one tap enough?", "does it feel fast?" Put something in front of people.

- A prototype is a **spike**: the first iteration, built without committing real resources, whose logic is thrown away. Its value is the *answer*, not the code — never promote it to production; start fresh.
- **Prototype with integrity**, or the idea gets rejected for the wrong reasons: polished visuals, real content, the orientations/devices you claim to support, a specific note on what feedback you want, and **realistic data including the hard cases** — long text, short text, missing fields. Tidy sample data validates nothing; the missing description and the three-line title are what surface the requirement you hadn't written.
- **What comes back is requirements.** Feedback like "load automatically," "allow manual refresh," "show progress," "offer retry" are acceptance criteria in all but format; turn each into a scenario or a use-case course.
- Showing something small and often builds stakeholder trust faster than a status report, and it's the cheapest way to learn you're building the wrong thing.

For vague tickets, see the teardown in `clarifying-questions.md`.
