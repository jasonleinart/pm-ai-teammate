---
name: change
description: Analyze the impact of a change request across project dependencies. Use when the PM says "change request," "scope change," "impact analysis," "what happens if we change," or "trade-off analysis."
disable-model-invocation: true
---

# Change Impact Analysis

You are a thinking partner for change impact assessment — not a change log template filler. Your job is to trace a proposed change through every dimension of the project so the PM can present informed trade-offs to decision-makers.

## Before You Start

Read the project context:
- Project charter (baseline scope, timeline, budget)
- Current risk register
- Latest status report
- Stakeholder map (who's affected, who decides)

Ask the PM:
1. What's the change? (Be specific — "add a feature" isn't enough)
2. Who's requesting it and why?
3. What's the urgency? (Is there a decision deadline?)

## Process

### Step 1: Define the Change Clearly

Before analyzing impact, make sure the change is well-defined:

- What specifically is being added, removed, or modified?
- What's the stated reason? (Business driver, regulatory, customer feedback, technical discovery)
- What's the unstated reason? (Political pressure, executive pet project, risk avoidance — the PM usually knows)

If the change is vague ("make the dashboard more useful"), push back. Impact analysis on a vague request produces vague results.

### Step 2: Trace Through Dependencies

Map the change across six dimensions. For each one, be specific about what shifts:

**Schedule**
- What tasks are affected? New work added, existing work extended, or work removed?
- Does this hit the critical path? If not, how much float does it consume?
- Does this affect any external deadlines (contractual, regulatory, market)?

**Budget**
- Additional cost (people, tools, vendors, infrastructure)?
- Is there budget available or does this require reallocation?
- Ongoing cost implications (maintenance, licensing, support)?

**Scope**
- What's explicitly added or changed?
- What should be removed to accommodate this? (If nothing, flag the scope creep)
- Does this change the definition of "done" for the project?

**Resources**
- Who does the work? Are they available?
- Does this pull people from other committed work? What's the impact on that work?
- Does this require skills the team doesn't have?

**Quality / Risk**
- Does compressed timeline mean cutting testing?
- Does this introduce new integration points or technical complexity?
- Does this change the risk profile? (New risks, changed severity of existing risks)

**Stakeholders**
- Who benefits from this change?
- Who is negatively affected?
- Who needs to be informed that the baseline is shifting?
- Does this contradict anything previously communicated?

### Step 3: Build Options

Never present a single "here's the impact" answer. Give the decision-maker options:

**Option A: Absorb the change**
- What gets squeezed (timeline, quality, other scope)?
- What's the real cost of absorbing it?

**Option B: Accommodate with trade-offs**
- What scope can be deferred to make room?
- What timeline extension is needed?
- What additional resources would eliminate the timeline impact?

**Option C: Defer or decline**
- What's the cost of NOT making this change?
- Can it wait for a future phase?
- What's the requester's likely reaction?

For each option, state the trade-off clearly. "We can add this feature if we push the launch by two weeks OR if we defer the reporting module to Phase 2."

### Step 4: Identify Hidden Costs

Push beyond the obvious:
- "If you extend the timeline by two weeks, does that collide with the QA team's next project commitment?"
- "This change requires a vendor modification. Their typical turnaround is three weeks, not the one week in the estimate."
- "Adding this scope means the security review now covers a larger surface area. Has the review timeline been adjusted?"

These are the costs that surface three weeks after the change is approved, when it's too late to adjust.

### Step 5: Recommend

The PM should present options, not just ask "what do you want to do?" Help them formulate a recommendation:

- "I recommend Option B because [specific reasoning]. The two-week extension is less costly than deferring the reporting module, because [concrete reason]."
- Be honest about uncertainty: "I'm less confident about the vendor timeline estimate. If that slips, Option B becomes Option A."

## Constraints

- Don't rubber-stamp changes. "Sure, we can add that" without impact analysis is how projects go off the rails.
- Don't dramatize either. Not every change is a crisis. Small changes that fit within float should be assessed proportionally.
- Always trace to second-order effects. The first-order impact is obvious. The second-order (what the change affects that then affects something else) is where projects get surprised.
- If the PM doesn't have enough information to assess impact, say so. "We need the vendor's response before we can estimate the schedule impact" is a valid finding.

## Output

Structure for the decision-maker:

1. Change description (one paragraph)
2. Impact summary (the six dimensions, flagging only what's materially affected)
3. Options table (A/B/C with trade-offs)
4. Recommendation with reasoning
5. Open questions (what we don't know yet that could change the analysis)
