# Smart LMS: product and technical vision

The source for the architecture, ADRs, specs and tickets. Terms follow the [glossary](../../GLOSSARY.md).

## Decision labels

- **[A] Agreed:** decided by the product owner. Build on it.
- **[P] Proposed:** a recommendation awaiting a decision.
- **[I] Idea:** the owner's original idea, not yet examined.
- **[O] Open:** needs a decision or research.

Only [A] items may become requirements.

## Problem

Many students fail to learn a skill because they don't practice enough. Those around them notice late, or without evidence:

| Who | What they lack today |
|---|---|
| Student | An outside view of their effort, progress and the reasons for their result |
| Teacher | Early notice of who needs help, and on what |
| Content creator | Whether material is understood, how long it takes, and whether it interests students |
| Owner, department head | The whole picture, and what to change |
| Payer | An honest account of progress |

Without a clear view of the causes, people turn to other ways of improving results, such as cheating or bribery.

## Product core [A]

> Detect that a student is falling behind → show the evidence → a teacher chooses an action → check whether it helped.

Outcome priority: **learning, then retention, then teaching quality.** Teaching quality comes last in order but must not be neglected.

## Principles

1. **[A]** Data quality comes before other features.
2. **[A]** The system analyzes; people decide. It never labels or discriminates.
3. **[A]** Statements by people are weighed alongside the data, not believed blindly.
4. **[A]** Identifying data is filtered out before anything reaches an LLM.
5. **[P]** Every collected field supports a decision someone makes.
6. **[P]** Every conclusion links to its evidence.
7. **[P]** AI output that affects a student is a draft until a person approves it.

## Market

- **[A]** Start in Uzbekistan with private learning centers.
- **[A]** Work beside a center's CRM first, owning all learning data; grow to replace the CRM later ([ADR 1](../adr/0001-learning-system-before-crm.md)).
- **[A]** Investigate universities and HEMIS separately.
- **[I]** Later, any institution that assesses learning and gives feedback. The system should adapt to different organizations or replace their existing system.

## Delivery cycle [A]

Grilling → agree on the version → prototype and architecture → development → ship to clients → repeat. No fixed deadlines.

## Contents

1. [Domain model](01-domain-model.md)
2. [Access control](02-access-control.md)
3. [Learning content](03-learning-content.md)
4. [Learning records](04-learning-records.md)
5. [Analysis, alerts and reports](05-analysis.md)
6. [AI](06-ai.md)
7. [Engagement and notifications](07-engagement-notifications.md)
8. [Billing](08-billing.md)
9. [Architecture drivers](09-architecture-drivers.md)
10. [Evaluation cases](10-evaluation-cases.md)
11. [Open decisions](11-open-decisions.md)

Supporting material: [research](../research/market-and-feasibility.md), [backlog](../backlog/README.md).
