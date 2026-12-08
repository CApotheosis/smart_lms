# 4. Learning records

The facts the analysis depends on. **[A]** Their quality comes before other features.

## What is recorded

Labels apply to recording the signal; the exact fields are **[P]**.

| Record | Key facts | Source | Status |
|---|---|---|---|
| Attendance | Present, late, absent, excused; who marked it and when | Teacher | [A] |
| Homework | Completed, missing or late; submission time; reason for lateness | Student, teacher | [A] |
| Independent practice | What was done, with proof where possible | Student | [A] |
| Scores and tests | Score, scale, attempt, topic | Teacher, system | [A] |
| Viewing | Share watched, finished or not, linked test result | System | [A] |
| Teacher feedback | On each homework and on overall performance | Teacher | [A] |
| Student feedback | On the teacher and the material | Student | [A] |
| Active study time | Approximate, stopping when the student is idle | System | [P] |
| Leave reason | Why an enrollment ended | Administrator | [P] |
| Login and logout times | Little analytical value; keep for security only | System | [P] |

## Strength of evidence [P]

1. Passed a test or demonstrated the skill
2. Submitted practice or homework
3. Watched or finished the material
4. Opened the material

**[A]** Viewing is valuable when no test exists, since many students skip homework and optional tests.

## Data quality rules [P]

- **Missing is not zero.** Keep "absent", "not marked" and "session cancelled" separate.
- **Every record has** an organization, subject, author, source, time it happened and time it was entered.
- **Corrections are traceable.** Students can dispute a wrong absence or score.
- **Scores keep their original scale.** Convert only for comparison.
- **Topics matter.** Link assignments and questions to topics; otherwise the system can say *who* is behind but not *on what*.
- **Entry must be quick.** Target: a teacher records a session in under two minutes, on a phone.
- **Completeness is measured** per group. Analyses state when data is too thin.

## Learning events [P]

Viewing, attempts and similar activity are stored as append-only events, separate from current records such as attendance and scores. Event naming can borrow from xAPI and Caliper without implementing either ([research](../research/market-and-feasibility.md#23-standards)).

## Open

- **[O]** Who defines topics, and how detailed they are
- **[O]** What counts as proof of independent practice
- **[O]** How long records are kept after a student leaves
