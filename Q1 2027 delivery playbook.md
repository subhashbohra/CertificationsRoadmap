# Q1 2027 delivery playbook

Dec 12, 2026 · @Subhash

## Reality check

Commit to all 11 features by 31 March, not 8 January. Ship them in six releases, one at the end of every two-week sprint. The 8 January release (R1) should carry 2–3 features, cut down to the smallest version that is still useful (MVP). Tell leadership this split on day one, so it reads as a plan and not as a slip later.

**Calendar to R1.** Between 14 Dec and the 8 Jan release there are 17 working days in India and 16 in the UK. Christmas Day and New Year's Day are holidays in both countries. The UK also has a substitute bank holiday on 28 Dec, because Boxing Day 2026 falls on a Saturday. Sprint 1 covers the whole period. If the R1 stories must be in UAT by end of day on 5 Jan, that leaves about 15 days. The first week goes on story writing and spikes, so only about 10 of those are build days.

**Capacity to R1.** Assume 6 delivery engineers (you are release owner, not a full-time developer), 10 build days each and 70% focus time. That gives about 42 person-days. If each person takes 3 days of holiday leave, it drops to about 30 person-days. That budget is the R1 scope, and nothing beyond it.

**Bank release gates.** Find out this week how far ahead your change request (CR) or CAB approval has to be raised. With a 5-business-day lead time, the CR for 8 Jan has to go in by 31 Dec, and many approvers will be on leave that week.

### Where your current approach needs adjusting

1. **Daily Jira updates measure activity, not delivery.** Without a named owner and a visible commitment, people write comments like "working on it" every day for three weeks. Keep the daily update as a hygiene rule. Build accountability from three things: a named owner per feature, a public commitment per sprint, and a working demo every Friday.
2. **Copilot is not a capacity plan.** AI tools speed up the coding. They do not supply domain knowledge, understanding of the system, or the willingness to own a problem. Plan at your team's normal pace and treat any gain from AI as buffer.
3. **"Non-negotiable" covers the outcome, not how much ships first.** Agree with the business what the minimum version of each feature is (the cut-down version that still delivers its value). That gives you room in the early releases without missing the Q1 commitment.
4. **A willingness problem is a people problem.** Handle it in one-to-one conversations with written expectations (see the section on low-willingness members). A Jira rule will not fix it.

## Q1 release and sprint calendar

Sprint 1 runs from 14 December to 8 January and ends with the R1 features working in UAT and signed off. Five two-week sprints follow, each ending in a release, with a buffer in the last 10 days of March. The cumulative feature targets are 2, 4, 6, 8, 10 and 11. Line up your bi-weekly leadership connects with the release dates, so every update reports a release that has shipped.

| Sprint | Dates | Goal | Release | Features complete (cumulative) |
| --- | --- | --- | --- | --- |
| Sprint 1 | 14 Dec – 8 Jan (4 weeks, holidays included) | Week 1: write stories, assign owners, run spikes (including Trino stage count and performance), lock R1 scope. Weeks 2–3: build with a reduced team. Week 4: deploy to UAT by 5 Jan, UAT testing 6–7 Jan | **R1: Fri 8 Jan**, working in UAT and signed off. Production go-live in the first change window after sign-off | 2 (MVP) |
| Sprint 2 | 11–22 Jan | Take R1 live in production, pick up R1 leftovers, ship the next two features | **R2: Fri 22 Jan** | 4 |
| Sprint 3 | 25 Jan – 5 Feb | Ship the next two features | **R3: Fri 5 Feb** | 6 |
| Sprint 4 | 8–19 Feb | Ship the next two features | **R4: Fri 19 Feb** | 8 |
| Sprint 5 | 22 Feb – 5 Mar | Ship the next two features | **R5: Fri 5 Mar** | 10 |
| Sprint 6 | 8–19 Mar | Ship the last feature, close gaps in the earlier MVPs | **R6: Fri 19 Mar** | 11 |
| Buffer | 22–31 Mar | Spill-over, defects, production hardening. Not planned in advance. Use an emergency release window only if needed | Contingency | 11 |

Each release ships every story that is Done. A feature too large for one sprint is built over two sprints and released behind a feature flag. It counts as complete in the release where it is switched on for users. Start the large, high-dependency features early, even if they finish in R4 or R5.

### Release routine inside each sprint (from Sprint 2)

| Sprint day | Step |
| --- | --- |
| Monday, week 1 | Sprint planning: confirm which stories and features this release carries |
| Friday, week 1 | Raise the change request for this sprint's release (assumes 5 business days' notice; adjust to your bank's lead time) |
| Wednesday, week 2 | Code freeze at end of day. Anything not In Test moves to the next release |
| Thursday, week 2 | Regression testing and release rehearsal |
| Friday, week 2 | Release, demo, sprint review and retrospective. Short release note to leadership the same day |

This leaves about 8 build days per sprint. A release every two weeks only works if regression testing is quick, so give priority to automated regression tests in Sprints 1–2. A manual regression cycle that takes 2 days will eat 20% of every sprint.

Adjust the release dates to your bank's change windows, and check the India holiday list for March, because Holi falls in that month.

### Deciding which feature goes in which release

Score each feature from 1 to 5 on four criteria in week 1 of Sprint 1, then sort:

| Criterion | Question it answers | Effect on placement |
| --- | --- | --- |
| Business value | How visible or valuable is this to the business when it ships? | High value goes earlier |
| External dependency | Does it need another team, a vendor, data access or an environment we don't control? | High dependency goes later, with a spike started in week 1 of Sprint 1 |
| Size and uncertainty | How much is still unknown? | Large and unclear goes later, with a spike first |
| Unblocks others | Do other features build on it? | Foundation features go first |

R1 should hold features that are high in value and low in dependency: wins the team can finish while half of it is away. The riskiest features still get a spike in week 1 of Sprint 1, even if they don't ship until R3. Most Q1 misses start as a risk that nobody looked at until February.

## Platform stabilisation track

Run the Trino problems as a separate workstream with its own owner, Jira stories and deadline of 5 Jan, not as background work. If the analytics features read through Trino views, queries that fail on the stage limit or run too slowly will block every one of those features in UAT.

**Goals for Sprint 1 (by 5 Jan, before UAT):**

- No production-shape query fails on the stage limit
- Each feature's key queries finish within a time target that is written into that feature's acceptance criteria
- One design standard for views that every new view follows

**Where to start** (to be refined once the query details are in):

| Problem | Likely cause | First checks and fixes |
| --- | --- | --- |
| Queries reach about 8,000 stages against a limit of 150 | Trino expands views inline. Views built on other views, especially with many UNION ALLs or joins, multiply into thousands of stages. Raising `query.max-stage-count` to 8,000 hides the problem and overloads the coordinator | Run EXPLAIN on a failing query to see where the stages come from. Flatten view chains. Store intermediate layers as Iceberg tables refreshed by Airflow, or as Trino materialized views if your Nessie catalog version supports them |
| Slow queries | Many small files, no partition pruning, missing table statistics, badly distributed joins | Schedule Iceberg maintenance from Airflow (`optimize`, `expire_snapshots`, `remove_orphan_files`). Check that partitioning matches the columns queries filter on. Run `ANALYZE` to collect statistics. Use EXPLAIN ANALYZE to spot full table scans and the join distribution |
| Creating and using views | Business logic spread across deeply nested views, with no layering | Agree three layers: raw data, curated tables (stored, not views), and thin presentation views. No view built on more than one other view |

Write each fix as a Jira story with measurable acceptance criteria. For example: "Given the feature 3 dashboard query on UAT data volumes, when it runs, then it uses fewer than 150 stages and completes in under N seconds."

## Ownership model

Each feature gets one named owner and a backup. You own the release, not the stories. With 11 features and 6 engineers, five people own two features each and one owns one. Pair every owner with a backup who already knows the feature, so leave or attrition doesn't stall it.

**The Feature Owner (one person for each feature):**

- breaks the feature into stories with acceptance criteria by 17 Dec, and you review them;
- presents the feature's status in standup and at the Friday demo;
- raises any blocker within 24 hours;
- names the scope cut early when the dates are at risk. Saying "we can ship A and B by 8 Jan, C moves to R2" in week one is ownership. Saying it on 7 Jan is failure.

**Your role (release owner):** set priorities, remove blockers, handle stakeholders and change approvals, and approve any change to scope. Don't take stories on the critical path. If you are coding, nobody is unblocking.

**Rotating Scrum lead (one engineer a week):** runs standup and checks the Jira hygiene report before standup. That frees your time and gives each person a visible leadership task.

### Who does what

R = does the work, A = accountable for the result, C = consulted, I = kept informed.

| Activity | Feature Owner | Backup | Rotating Scrum lead | You | Leadership |
| --- | --- | --- | --- | --- | --- |
| Break features into stories and write acceptance criteria | R, A | C | — | Approves | — |
| Daily Jira update | R, A | R for own tasks | Checks | Reviews | — |
| Build and test stories | R, A | R | — | I | — |
| Raise blockers | R | R | Tracks | A (resolves) | Escalation |
| Change scope inside a release | Proposes | C | — | A | I |
| Change scope across Q1 | C | — | — | R | A |
| Release go / no-go | C | — | — | A | I |
| Bi-weekly leadership update | Provides input | — | Compiles metrics | R, A | I |

Record the owner assignment on the Feature issue in Jira (Assignee = Feature Owner, plus a Backup field or label) so ownership is visible to everyone, including leadership.

## Jira standards

A story enters a sprint only if it is 3 days of work or less, has testable acceptance criteria, and has a named owner. Anything bigger hides risk until the final week.

**Hierarchy.** Feature (Epic) → Story (1–3 days, delivers something you can show) → Sub-task (half a day to 1 day, technical steps). Each feature should come out at about 6–12 stories.

**Required fields on every story:** summary, description in the template below, acceptance criteria, Assignee, Story Points (1, 2, 3 or 5; split anything above 5), Fix Version (R1 to R6), Sprint, parent Feature, and a Dependency link where one exists.

**Workflow states:** To Do → In Progress → In Review (code review) → In Test → Done. Add a Blocked flag rather than a separate state, so a blocked story stays visible where it sits.

### Story template

```markdown
Summary: [Actor] can [capability] so that [outcome]

Context
- Why this matters, and which feature and release it belongs to
- Links: design, API spec, data source, related stories

Scope
- In: what this story covers
- Out: what it explicitly does not cover

Acceptance criteria
AC1 - Given [precondition], when [action], then [observable result]
AC2 - Given ..., when ..., then ...
AC3 (negative path) - Given [invalid input or failure], when ..., then [error handled as specified]

Non-functional requirements (only where they apply)
- Performance, security / audit logging, observability

Test evidence required
- Unit tests, an integration test, a screenshot or log attached to the Jira issue

Dependencies
- Team or system, and the date it is needed by
```

**Rules for acceptance criteria:** 3–6 per story, each one testable by someone who didn't write the code. At least one covers a failure or negative path. Avoid words like "should work properly" or "user-friendly": if it can't be shown as pass or fail, it isn't an acceptance criterion.

### Definition of Ready (before a story enters a sprint)

- Written in the template, with acceptance criteria agreed with you or the business
- Estimated at 5 points or less
- Dependencies identified, and any external one has a confirmed date
- Owner assigned, and test data and environment known

### Definition of Done (before a story moves to Done)

- Every acceptance criterion shown as passing, with evidence attached in Jira
- Code reviewed and merged, and the pipeline green
- Unit test coverage meets the team standard, and no new high or critical security findings
- Deployed to the test environment, with a working demo
- Documentation or runbook updated where relevant

### Using Copilot for the story breakdown

Have each Feature Owner draft their stories with Copilot, then refine them. This is where the AI tools save real time. Suggested prompt:

```markdown
You are a senior engineer. Break this feature into user stories of 1-3 days each.
For each story give: a summary in "As a / I can / so that" form, scope in and out,
3-6 acceptance criteria in Given/When/Then form (including one failure path),
dependencies, and an estimate of 1, 2, 3 or 5 points.
Feature: <paste the feature description and business goal>
System context: <stack, services touched, constraints>
```

The owner checks every acceptance criterion against the real system before the story goes to the refinement session. Copilot drafts, and the owner signs off.

## Daily and weekly rhythm

Hold one 15-minute standup a day at 14:00 IST (08:30 UK), with Jira updated by 13:30 IST. Run it as a walk across the board, not as a status report from each person.

### Daily update rule (posted as a Jira comment on each active story, by 13:30 IST)

```markdown
Done: what moved since yesterday (an acceptance criterion passed, a PR raised, something deployed)
Next: what will be true by tomorrow's standup
Blocker: none, or the blocker plus who is needed to clear it
Confidence: Green / Amber / Red for the story finishing in this sprint
```

A comment like "Working on it" doesn't count as an update. If a story has had no update for 24 hours, the Scrum lead raises it in standup.

### Standup format

1. Go through the board right to left: In Test, then In Review, then In Progress. Finishing work comes before starting new work.
2. For each blocked or Amber/Red story, the owner says what's needed, and the person who can help is named on the spot.
3. Check work in progress: at most 2 stories per person, with a target of 1.
4. Anything that needs more than 2 minutes moves to a follow-up straight after standup with only the people involved.

### Escalation ladder

| Blocker age | Who acts | Action |
| --- | --- | --- |
| Same day | Feature Owner | Raise in standup and flag in Jira |
| 24 hours | You | Contact the blocking team directly and agree a date |
| 48 hours | You → leadership | Escalate with a specific ask ("need X from team Y by date Z") |
| Threatens the release date | You | Propose a scope cut or a date move and get a decision within 1 day |

### Weekly cadence

| Day | Event | Length | Purpose |
| --- | --- | --- | --- |
| Monday | Week plan | 30 min | Each owner commits to the stories that will reach Done this week |
| Wednesday | Risk review | 30 min | Check the burndown and blockers, and decide any scope cut now rather than on Friday |
| Friday | Demo | 45 min | Each owner shows the stories that reached Done, running in the test environment. No demo means not done |
| Friday | Weekly snapshot | 15 min (you) | Record the metrics below in your running leadership update |
| Every 2 weeks | Sprint review and retrospective | 90 min | Close the sprint, record committed vs delivered, and agree 1–2 process fixes |
| Every 2 weeks | Leadership connect | Your slot | The update in the template below |

The Friday demo is the strongest accountability tool you have. People who stay quiet in standup can't avoid it, and it makes progress visible without you checking up on anyone.

## Metrics

Report five numbers to leadership and keep three for the team. Leadership cares about outcomes and predictability. Hygiene and individual numbers are for coaching the team, not for the leadership slide.

### For leadership (every two weeks, trend shown sprint over sprint)

| Metric | Definition | Target |
| --- | --- | --- |
| Features delivered vs plan | Features released to production against the release plan (cumulative x of 11) | 2 by 8 Jan, 4 by 22 Jan, 6 by 5 Feb, 8 by 19 Feb, 10 by 5 Mar, 11 by 19 Mar |
| Sprint say / do ratio | Story points Done ÷ story points committed at sprint planning | ≥ 85% (expect 70–80% in the holiday sprint) |
| Acceptance criteria pass rate | Acceptance criteria shown as passing at the demo ÷ acceptance criteria in completed stories | 100% (no partial Done) |
| Escaped defects | Defects found in UAT or production for each release | ≤ 2 per release, 0 critical |
| Release confidence | Green / Amber / Red for the next release, with the reason | Green, or Amber with a recovery plan |

### For the team (weekly, internal)

| Metric | Definition | Target |
| --- | --- | --- |
| Blocker age | Average hours a story stays flagged as Blocked | < 24 hours |
| Cycle time | Days from In Progress to Done for each story | ≤ 4 days |
| Jira hygiene | Share of active stories with a valid update in the last 24 hours | ≥ 95% |
| Carry-over | Story points rolled into the next sprint ÷ committed | < 15% |

Keep individual numbers (stories closed per person, how many updates each person missed) for your one-to-one conversations only. Showing them in public turns metrics into a blame tool, and people start gaming them.

**Baseline first.** Record the commitment on 18 Dec, at the end of week 1 of Sprint 1, and don't edit it afterwards. Every later update compares against that baseline. Being predictable against a published plan is what leadership remembers.

## Bi-weekly leadership update

Keep the update to one page, with the status and any decision you need at the top. Leadership should know the state of Q1 in 30 seconds, and should never hear about a slip for the first time on a release date.

```markdown
Q1 2027 delivery - Update #N (date) - Overall: GREEN / AMBER / RED

Headline (one sentence)
  e.g. "R1 shipped on 8 Jan with 3 of 3 features; R2 on track for 5 Feb."

Decision or support needed (only if there is one)
  e.g. "Need data access from team X by 20 Jan or feature 5 moves to R3."

Feature status (all 11, always the same order)
  Feature | Owner | Release | Status (Done / On track / At risk / Not started) | Note

Numbers this sprint (with the last sprint for comparison)
  Features delivered: x / 11 (plan: y)
  Say / do ratio: x% (last sprint: y%)
  Acceptance criteria pass rate: x%
  Escaped defects: x (critical: y)

Business value delivered
  What users or the business can now do, in business terms, not technical ones

Top 3 risks and mitigations
  Risk | Impact | Mitigation | Owner | Date

Next two weeks
  Commitments for the next sprint, which become the baseline for the next update
```

Three habits make this update work:

1. **Report against the published plan every time.** Leadership trusts the trend line more than any single number.
2. **Bring options, not just problems.** A risk comes with "here is what I propose and what I need from you."
3. **Credit owners by name for delivered features.** It shows you built a team that delivers, which is the leadership signal you're after, and it motivates the people doing the work.

## Handling low-willingness team members

Work out the cause before you act on the behaviour. What looks like low willingness is often unclear expectations, low confidence with the system, or feeling overlooked. Each needs a different fix. Have a 30-minute one-to-one with each team member in the week of 14 Dec, before work is assigned.

| What you observe | Likely cause | What to do |
| --- | --- | --- |
| Says yes in standup, then nothing moves | Unclear on what "done" means, or stuck and not saying so | Smaller stories, written acceptance criteria, a mid-week check on that story only |
| Avoids unfamiliar work | Skill or confidence gap (Copilot doesn't fix a gap in system knowledge) | Pair them with a stronger engineer for one sprint, and give them a story they can demo |
| Does the minimum, doesn't engage | Low motivation: no visible stake, or feels overlooked | Give them a Feature Owner role with a visible demo slot, and credit them in front of leadership |
| Ignores agreed expectations after support | A willingness or performance issue | Formal process (below) |

### Formal process if support doesn't work

1. **Write down the expectation.** After the one-to-one, send a short email: their features, their stories, the daily update rule, the Friday demo. Ask them to confirm.
2. **Review after one sprint (by 22 Jan).** Use the evidence Jira already holds: commitments vs Done, update gaps, missed demos. Talk about facts, not attitude.
3. **Escalate with evidence.** If nothing changes after a second sprint, bring in HR under the bank's performance process, with the written expectations and the Jira record.

**Protect the critical path either way.** Don't give an R1 feature to someone you have doubts about. Make them the backup, or give them an R2 feature so the plan doesn't depend on them changing. The detailed Jira structure is useful here because it produces the evidence. But it only works if the expectations were written down and agreed in advance.

## Action plan to R1

By Friday 18 Dec the plan for the whole quarter should be locked: owners named, all stories written, R1 scope fixed and the leadership baseline sent. The next three weeks only carry it out.

### Weekend, 12–13 Dec (you)

- [ ] Draft your scores for the 11 features (value, dependency, size, unblocks others) and a first R1–R6 split
- [ ] Draft the feature owner and backup assignments
- [ ] Collect leave plans for 21 Dec – 2 Jan from all 6 engineers

### Week 1 of Sprint 1: plan and lock scope, 14–18 Dec

- [ ] **Mon 14:** 60-min kickoff covering the Q1 goal, release plan, ownership model, Jira standards and the daily update rule. Confirm owners, including an owner for the platform stabilisation track.
- [ ] **Mon 14:** Confirm the change request (CAB) lead time and the deadline to raise the CR for 8 Jan
- [ ] **Mon 14 – Tue 15:** One-to-one with each engineer (30 min each)
- [ ] **Tue 15 – Wed 16:** Feature Owners draft stories with Copilot in the template. You review two features a day.
- [ ] **Wed 16:** Start spikes on the 2–3 riskiest features, whatever release they're planned for, plus the Trino stage-count and performance issues
- [ ] **Thu 17:** Refinement session: check every R1 story against the Definition of Ready and estimate it. Check R1 points against the \~30 person-day capacity.
- [ ] **Fri 18:** R1 scope lock and commitment for the rest of Sprint 1. Send expectation emails to the team.
- [ ] **Fri 18:** Send the baseline note to leadership: the Q1 plan, the R1–R6 split, owners, top risks

### Week 2: Sprint 1, 21–24 Dec

- [ ] Daily standup and update rule in force from Mon 21
- [ ] **Wed 23:** Risk review. Decide any R1 scope cut before the holidays, not after.
- [ ] **Thu 24:** Short demo of whatever is done, plus a handover note for anyone going on leave
- [ ] Raise the change request for 8 Jan as soon as the scope is stable

### Week 3: Sprint 1, 28–31 Dec (thin team, UK off on 28 Dec)

- [ ] Short standups with whoever is working; owners on leave hand over to their backups
- [ ] Focus on finishing stories in progress, not starting new ones
- [ ] **Thu 31:** Check that the change request is approved

### Week 4: R1 week, 4–8 Jan

- [ ] **Mon 4:** Go / no-go review of every R1 story. Anything that cannot be in UAT by end of day 5 Jan moves to R2.
- [ ] **Tue 5:** R1 stories deployed to UAT by end of day
- [ ] **Wed 6 – Thu 7:** UAT testing with business users, fixes, release notes. Raise the production change request for R1 go-live
- [ ] **Fri 8:** End of Sprint 1. R1 working in UAT, stakeholder demo, UAT sign-off. Short note to leadership the same day
- [ ] **Mon 11:** Sprint 1 retrospective and Sprint 2 planning

## Risk register

The biggest risk to R1 is the holiday period, not the amount of work. Review this list at every Wednesday risk review and copy the top three into each leadership update.

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| Holiday leave cuts R1 capacity below plan | High | High | Collect leave plans by 14 Dec, size R1 to about 30 person-days, keep backups ready | You |
| Change approval (CAB) delayed by approvers on leave | Medium | High | Confirm lead time on 14 Dec, raise the CR as early as possible, line up a backup approver. From R2 on, raise each release's CR on the Friday of sprint week 1 | You |
| External team or vendor dependency not delivered | Medium | High | Spikes in week 1 of Sprint 1, dates confirmed in writing, escalate after 48 hours | Feature Owner |
| Test environment or data not available | Medium | Medium | Book environments and test data in week 1 of Sprint 1 and record them in the Definition of Ready | Feature Owner |
| One or two people don't deliver on commitments | Medium | High | Keep them off R1 critical-path features, pair them up, follow the formal process | You |
| Scope creep from stakeholders during the quarter | Medium | Medium | Every scope change needs your approval and is traded against something of equal size | You |
| Key-person dependency (only one person knows a system) | Medium | High | Backup on every feature, pairing, short handover notes | Feature Owner |
| Defects pile up into March | Medium | Medium | Definition of Done strictly applied, regression testing before each release, March buffer | Rotating Scrum lead |

**Top technical risk:** Trino stage-limit failures and slow queries block UAT for the analytics features. The mitigation and owner are in the platform stabilisation track.

**Open question:** add the 11 feature names, a one-line description and known dependencies for each. With those, the stories with acceptance criteria can be drafted for every feature, ready to load into Jira.
