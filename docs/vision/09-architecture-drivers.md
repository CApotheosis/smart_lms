# 9. Architecture drivers

Requirements that shape the architecture. Technology is chosen after the first version is agreed.

## Constraints

| Driver | Consequence | Status |
|---|---|---|
| Many organizations, strictly separated | Every record belongs to an organization; separation is enforced below the application code too, and tested | [P] |
| Large organizations may need a dedicated server | Organizations can be moved to their own database or server without code changes | [I] |
| Uzbek (Latin and Cyrillic), Russian, English | Interface translation; personal details can be entered in Russian or either Uzbek script; [P] search works across both scripts | [I] |
| Minors' data | Guardian consent, minimal collection, export and deletion | [P] |
| Uzbek data law | Data location and cross-border transfers affect hosting and AI provider | [O] |
| Teachers work on phones | Mobile-first web for daily entry; tolerate weak connections | [P] |
| Website, not a native app | No background tracking; activity data is approximate | [I] |
| Telegram is an outside channel | Queued sending within Telegram's limits | [P] |

## Security

- **[A]** Temporary, logged support access, and two-factor authentication.
- **[P]** Encryption in transit and at rest, an audit log of access to student records, tested backups, and isolation between trial and paying organizations.

## Integrations

- **[P]** Excel import of students, groups and schedules in the first version.
- **[P]** Attendance is marked only in our system, with an export for the center's CRM.
- **[O]** Direct connections to existing CRMs.
- **[A]** Investigate HEMIS. yonda.uz is in the [backlog](../backlog/README.md).

## Components [P]

One deployable application with clear internal modules, plus a background worker. Separate services aren't justified at this stage.

```mermaid
flowchart LR
    Web[Web app] --> App
    TG[Telegram bot] --> App
    subgraph App[Application]
        ID[Identity and access]
        CT[Content]
        LR[Learning records]
        AN[Analysis and alerts]
        RP[Reports]
        BL[Billing and metering]
        NT[Notifications]
        AI[AI gateway]
    end
    App --> DB[(Database)]
    App --> FS[(File storage)]
    App --> W[Background worker]
    AI --> LLM[LLM provider]
```

## Expected ADRs

1. Organization separation and dedicated deployments
2. Current records versus append-only events
3. Permissions and scopes
4. AI gateway, filtering and provider
5. Hosting and data location
6. Rule-based analysis before machine learning
7. Application stack
8. Video storage and delivery

## Open

- **[O]** Expected numbers of organizations, students and simultaneous users
- **[O]** Required availability and acceptable data loss
- **[O]** Team size, skills and hosting budget
