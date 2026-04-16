# AI Platform QA and Evaluation Framework

A practical framework for evaluating AI SaaS platforms
during beta or pre-launch phases. Built from a real
engagement: 7 team members, 1,438 events analyzed,
50+ features assessed, 7 critical gaps found before
first client onboarding.

---

## The problem this solves

Most teams measure QA by volume. Bugs filed. Sessions
logged. Features clicked. Volume is not coverage.

A team can generate thousands of events and still miss
five critical features entirely. This framework measures
coverage and quality, not activity.

---

## When to use this

- Before a beta launch or first client onboarding
- When inheriting a platform with unknown test coverage
- When a team is testing but gaps are suspected
- When leadership needs a readiness summary, not a
  bug ticket list

---

## What you need before starting

- Access to your analytics tool (PostHog, Mixpanel,
  Amplitude, or equivalent)
- A complete list of platform features and workflows
- At least one week of real team usage data
- Access to existing bug reports or QA logs

---

## The four evaluation dimensions

---

### Dimension 1: Feature coverage analysis

Map every feature against actual testing activity.
The goal is to surface what has not been tested,
not celebrate what has.

**Steps:**

1. List every feature, page, and workflow in the
   platform. Be exhaustive.

2. Pull event data from your analytics tool filtered
   by the QA period.

3. Map events to features. Create a simple table:

```
Feature          Events logged    Coverage status
Billing          3                Critical gap
Auth / OAuth     0                Critical gap
Core workflow    847              Covered
Search           221              Covered
Reporting        12               Gap
```

4. Flag anything with under 20 events as a gap.
   Flag anything with zero events as a critical gap.

5. Cross-reference critical gaps against features
   that are client-facing, revenue-related, or
   security-adjacent. These are your highest risk.

**What good looks like:**
Every client-facing and revenue-critical feature
has meaningful coverage before launch. No zeros.

**Real example:**
5 features had near-zero coverage before a beta
launch: billing, analytics, OAuth, pipeline, and
portal integrations. None were flagged until this
analysis was run.

---

### Dimension 2: Team activity distribution

Uneven testing load is a risk signal. When two people
do 57% of all activity, the platform has not been
stress-tested across different user types.

**Steps:**

1. Pull per-user event counts for the evaluation
   period from your analytics tool.

2. Calculate each person's share of total activity:

```
Team member    Events    Share of total
Person A       412       28.6%
Person B       409       28.4%
Person C       201       14.0%
Person D       189       13.1%
Person E       142       9.9%
Person F       61        4.2%
Person G       24        1.7%
```

3. Flag anyone below 10% as under-contributing.
   Flag anyone above 30% as over-concentrated.

4. Check whether under-contributors own features
   that have low coverage. This is usually where
   gaps come from.

**What good looks like:**
No single person above 25% of total activity.
Every team member above 10%. Coverage spread
across different user perspectives.

**Real example:**
2 of 7 team members did 57% of all activity.
The 5 remaining members had almost zero coverage
on billing and auth workflows.

---

### Dimension 3: UX friction and rage-click analysis

Rage clicks reveal where users are trying to do
something the interface will not let them do. They
do not always surface in bug reports. Analytics
finds them first.

**Steps:**

1. Enable rage-click tracking in your analytics tool
   if not already active.

2. Pull rage-click events for the evaluation period
   grouped by page and element.

3. For each rage-click incident, document:

```
Page:           [where it happened]
Element:        [what was being clicked]
Frequency:      [how many times]
Workflow:       [what the user was trying to do]
Priority:       [Critical / High / Medium]
```

4. Map incidents to user workflows. Ask: is this
   a bug, a design failure, or a missing feature?

**What good looks like:**
Zero rage-click incidents on core user workflows
before client onboarding. Any identified incidents
have a documented resolution or accepted risk.

**Real example:**
2 rage-click incidents on opportunity detail pages
pointed to an interaction pattern that was not
behaving as expected. Neither had been flagged
through standard bug reporting.

---

### Dimension 4: Reporting quality

Stats without context generate noise, not decisions.
If a daily report does not tell the reader what to
do differently, it is not a useful report.

**Steps:**

1. Pull your current QA or usage reports.

2. For every metric, ask: what should someone do
   differently because of this number?

3. If the answer is nothing, restructure the metric
   or remove it.

4. Use this report format instead:

```
QA Coverage Report — Week of [date]

Overall status: [one sentence]

Coverage by area:
Feature          Events    Status
[Feature]        [n]       Covered / Gap / Critical gap

Team activity:
[Name]           [Events]  [% of total]

Critical gaps this week:
1. [Feature] — [why it matters] — [recommended owner]
2. [Feature] — [why it matters] — [recommended owner]

UX friction flagged:
[Page] — [what the data shows] — [recommended action]

Actions before next week:
1.
2.
```

**What good looks like:**
Every report ends with numbered actions. Leadership
can read it in 3 minutes and know exactly what needs
to happen before the next cycle.

---

## Bug report standard

Bugs filed without reproduction context do not get
fixed reliably. Every bug report should answer
five questions before it is submitted.

```
Title: [short description of the failure]

Environment: Production / Staging / Admin
Date observed:
Reported by:

What I was doing:
[one sentence on the user workflow]

Expected behavior:
[what should have happened]

Actual behavior:
[what happened instead]

Steps to reproduce:
1.
2.
3.

Impact:
[who is affected and what breaks if not fixed]

Priority: Critical / High / Medium / Low

Evidence:
[screenshot, recording, or log reference]
```

---

## Pre-launch readiness checklist

Run this before any beta launch or client onboarding.
Unchecked items need to be explicitly accepted by
leadership, not quietly ignored.

**Coverage**
- [ ] All revenue-critical features have test coverage
- [ ] All auth and security flows have been tested
- [ ] All client-facing workflows tested by at least
  3 different team members
- [ ] Coverage gaps documented and accepted or resolved

**Bugs**
- [ ] All critical bugs resolved or have a documented
  workaround
- [ ] High priority bugs have an owner and timeline
- [ ] Bug backlog reviewed by someone with product
  authority

**UX friction**
- [ ] Rage-click incidents reviewed and addressed
- [ ] Critical interaction failures resolved or
  documented with accepted risk

**Reporting**
- [ ] Leadership has a coverage status summary,
  not just activity volume
- [ ] Open risks explicitly communicated and accepted
  before launch date

---

## Adapting this framework

This works for any AI SaaS platform in beta or
pre-launch. PostHog is used in the examples but
the methodology applies to any analytics tool.

Start with Dimension 1 every time. Feature coverage
analysis surfaces the highest risk gaps fastest.
The other three dimensions build on what you find.

---

## Stats from the engagement this was built from

| Metric | Value |
|--------|-------|
| Evaluation period | 8 days |
| Total events analyzed | 1,438 |
| Team members tracked | 7 |
| Features evaluated | 50+ |
| Critical gaps identified | 7 |
| Bug reports produced | 12+ |

---

*Part of the [ops-frameworks](https://github.com/srush3003/ops-frameworks) repo by Srush*  
*LinkedIn: <a href="https://linkedin.com/in/srushti-pagrut" target="_blank">linkedin.com/in/srushti-pagrut</a>*
