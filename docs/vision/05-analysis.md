# 5. Analysis, alerts and reports

## Learning status [A]

| Status | Meaning | Response |
|---|---|---|
| On track | Neither of the states below | None |
| Practice gap | Homework or catch-up work is missing, but results are still good | Shown in the teacher's weekly report; no alert |
| Falling behind | Results drop, or so much work is missing that there is no recent evidence of learning | Alert to the teacher, who chooses an action |

Organizations can adjust the thresholds, starting from our defaults.

**[P]** Add "Not enough data" for new students and poorly kept records, so that a center's missing entries don't look like a student's failure.

**[P]** Start with visible rules, not machine learning. Exact default thresholds are **[O]**.

**[P]** Retention risk is calculated separately. Payment delays may affect it, but never the learning status.

## Alert loop [P]

```mermaid
stateDiagram-v2
    [*] --> Open: rule triggered
    Open --> Acting: teacher chooses an action
    Open --> Dismissed: teacher gives a reason
    Acting --> FollowUp: check date arrives
    FollowUp --> Resolved: it helped
    FollowUp --> Acting: try another action
    FollowUp --> Escalated: needs a manager
    Escalated --> Acting: manager chooses an action
    Resolved --> [*]
    Dismissed --> [*]
```

- An alert contains the evidence, possible reasons to check, a suggested action and a check date.
- A student has at most one open learning alert per enrollment; new evidence is added to it.
- Dismissal reasons are used to tune the thresholds.
- An unanswered alert goes to the department head or owner after a set time.

Possible actions **[I]**: extra lessons, a special approach, a change of group or teacher, or accepting that the student leaves.

## Reports

- **[A]** Weekly reports and on-demand analyses.
- **[O]** On-demand limit: the idea is two in addition to the weekly report, per student and period to be decided.
- **[O]** Whether to run an analysis after each homework deadline.
- **[P]** A report to a payer is approved by the teacher before it is sent.

## Evaluating students [I]

Organizations can define their own evaluation criteria or use the defaults.

## Evaluating teaching quality [O]

**[P]** constraints: compare groups only when their level and data are comparable, use several sources, and never rank teachers on student scores alone.

## Feedback

**[I]** Feedback from teachers and students matters because numbers don't always tell the truth. Optional anonymity helps people speak freely, while negative feedback needs grounds.

**[P]** Two channels:

1. **Anonymous:** shown only in totals, and only above a minimum number of responses. Never linked to a student's record.
2. **Named:** may be analyzed with the student's data and followed up.

### When a struggling student leaves negative feedback [I]

Treat it as a reason to look for causes early, not as proof against either side. Check engagement in lessons, how hard the material is, completed work, and circumstances such as age, an unfamiliar topic or studying only because parents insist. Then consider the actions above.

**[P]** This applies to named feedback only. Who is told is **[O]**; the original idea was the teacher, parents, department head and management.

## Quality

**[A]** The analysis is tested against [evaluation cases](10-evaluation-cases.md), including end to end, and the set grows with real cases and feedback.

**[P]** Product measures: share of alerts acted on, share dismissed as wrong, share of actions that helped, and data completeness.
