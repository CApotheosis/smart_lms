# 1. Domain model

The whole model is **[P]** unless marked otherwise. It describes concepts, not database tables.

```mermaid
erDiagram
    PERSON ||--o{ MEMBERSHIP : holds
    ORGANIZATION ||--o{ MEMBERSHIP : has
    ORGANIZATION ||--o{ DEPARTMENT : "may have"
    ORGANIZATION ||--o{ COURSE : owns
    COURSE ||--o{ LESSON : contains
    LESSON ||--o{ MATERIAL : collects
    COURSE ||--o{ GROUP : "is taught to"
    GROUP ||--o{ ENROLLMENT : has
    MEMBERSHIP ||--o{ ENROLLMENT : "studies through"
    GROUP ||--o{ SESSION : meets
    LESSON ||--o{ SESSION : "is taught in"
    SESSION ||--o{ ATTENDANCE : records
    ENROLLMENT ||--o{ ATTENDANCE : has
    GROUP ||--o{ ASSIGNMENT : receives
    ASSIGNMENT ||--o{ SUBMISSION : collects
    ENROLLMENT ||--o{ SUBMISSION : makes
    SUBMISSION ||--o{ ASSESSMENT : receives
    ENROLLMENT ||--o{ ALERT : raises
    ALERT ||--o{ INTERVENTION : "leads to"
    INTERVENTION ||--o{ FOLLOW_UP : "is checked by"
```

## Concepts

| Concept | Meaning |
|---|---|
| Person | One human with one login across all organizations |
| Membership | A person's place in one organization, with one or more scoped roles |
| Lesson / Session | The planned content / one actual meeting of a group |
| Enrollment | A student's time in a group: start, pauses, end and leave reason |
| Assignment | Homework or a test given to a group or student, with a deadline |
| Submission | One attempt, on time or late |
| Assessment | A score or comment on a submission, with its author |
| Intervention | What a teacher decided to do about an alert |
| Follow-up | A later check of whether it helped |
| Payer link | Connects a payer to a student and defines which reports they may request |

## Rules

- **[I]** An owner can have several organizations, and an organization can have several owners.
- **[A]** One person can hold several roles.
- **[I]** Those roles can be in different organizations: an owner in one may be a student or teacher in another.
- **[A]** Individual tutoring is a group with one student.
- A department is optional; a solo teacher needs none.
- Learning records belong to an enrollment, so the same student in two groups is analyzed separately.
- No learning record crosses an organization boundary.
- Corrections keep the earlier value, its author and the time.

## Open

- **[O]** Can a session cover several lessons, or a lesson several sessions?
- **[O]** What happens to records when a student changes group or returns after leaving?
- **[O]** How self-paced courses fit, since they may have no group or teacher
