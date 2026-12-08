# 2. Access control

## Model

- **[A]** Roles are flexible and combinable, from a solo teacher to a large organization.
- **[P]** Code checks **permissions**, never role names. A role is a ready-made set of permissions, assigned with a **scope**: organization, department, group or self.
- **[P]** Owners can copy a ready-made role and switch permissions on or off. No free-form role builder at first.

## Roles

| Role | Scope | Responsibilities | Status |
|---|---|---|---|
| Platform admin | Platform | Active organizations, billing across organizations, growth and engagement metrics | [I] |
| Owner | Organization | Reports, accounts, analyses of students and teachers, all learning content | [I] |
| Department head | Department | Manages the department and its people; edits and approves AI-made tasks | [I] |
| Content creator / moderator | Organization or department | Creates content; edits and approves AI-made tasks | [I] |
| Teacher | Group | Feedback on students [I]; attendance, homework, assessment, acting on alerts | [P] |
| Teaching assistant | Group | Limited set of teacher permissions | [I] |
| Administrator | Organization | Groups, schedules, enrollments | [I] |
| Accountant | Organization | Payments and billing, without learning records | [I] |
| Student | Self | Studies, submits, gives feedback, sees own progress | [P] |
| Payer | Linked student | Requests progress reports | [A] |

**[I]** An owner can create other owners with equal or restricted access, but cannot manage the accounts of existing owners.

## Visibility [P]

| Data | Student | Teacher | Department head | Owner | Payer |
|---|---|---|---|---|---|
| Attendance, homework, scores | Own | Own groups | Department | All | Linked student, in reports |
| Feedback to the student | Own | Own groups | Department | All | Summary |
| Internal teacher notes | No | Own groups | Department | All | No |
| Alerts and interventions | [O] | Own groups | Department | All | No |
| Anonymous feedback | No | Totals | Totals | Totals | No |

## Payers [A]

Anyone paying for a student, whether a parent or an organization, can request an honest report on progress. Parent reporting must be agreed, and mainly applies when the parent pays or the student is underage.

**[P]** Adult students are told about, and consent to, reports to a payer.

## Platform admin access

- **[A]** No standing access to organizations' data. Support access is temporary and logged.
- **[P]** The organization approves each access, which is read-only by default.
- **[P]** Two-factor authentication is mandatory for platform admins and owners, optional for others.

## Sign-in

- **[I]** Telegram and email deliver login codes and notifications; each user sets up at least one.
- Constraint: a Telegram bot can't message someone by phone number alone. The user must start the bot. Telegram's separate paid Gateway can send codes to a number ([research](../research/market-and-feasibility.md#45-telegram)).
