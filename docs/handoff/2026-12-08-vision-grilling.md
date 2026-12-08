# Handoff: vision grilling

## Where we are

The repo contains documentation only, no code. We are in the first step of the delivery cycle: grilling, to agree on the first version. Questions 1–4 are answered and recorded.

## Read first

1. [Vision](../vision/README.md), including its decision labels
2. [Open decisions](../vision/11-open-decisions.md): the question order; items 1 and 2 are done
3. [Glossary](../../GLOSSARY.md) and [ADR 1](../adr/0001-learning-system-before-crm.md)
4. [Agent to-do](../agents/todo.md)

Use the [research](../research/market-and-feasibility.md) when a question needs it; it is long, and its evidence labels matter.

## How the owner wants to work

- Recommend an answer with each question. The grilling skill asks one question at a time.
- Update the vision as decisions are made, in English.
- The vision is the technical source for architecture, ADRs and development.
- No deadlines. Plan, divide, deliver, repeat.
- `docs/owner/` is the owner's folder, with their own to-do list and archived initial vision. Future documents should not reference the archive.
- Specs and tickets are Markdown, with default triage labels. See [issue tracker](../agents/issue-tracker.md).

## Next question

Open decision 3: **who defines topics, and how detailed are they?** Without topics the system can say who is falling behind, but not on what.

Suggested recommendation, not yet put to the owner: each lesson has one to three topics. AI may suggest them from the lesson material, and the teacher confirms. Homework and tests inherit the lesson's topics by default, so teachers do no extra tagging. Test it on an IT lesson, an English lesson and a practical haircut.

## Unresolved from the last exchange

- **Instruction file:** the skills setup still needs an `## Agent skills` block in `CLAUDE.md` or `AGENTS.md`. `CLAUDE.md` was recommended; the owner has not answered. The block should point to the three setup files in `docs/agents/`.
- **First-version focus:** the owner said to "concentrate on these at first", right after listing the hairdressing client's three requests. It may mean those requests, or IT and English. Confirm when agreeing the scope (decision 12).
- **Pilot center:** which system the center that accepted the price uses today is unknown.

## Time-sensitive

The Learning Centers Forum in Tashkent runs 11–13 December 2026. The owner is trying to get in; ask what they learned.

## Suggested skills

- `anthropic-skills:grill-with-docs`: continue the session. It uses `grilling` and `domain-modeling`. The latter's `anthropic-skills` version says `CONTEXT.md`; this repo uses `GLOSSARY.md`.
- `mattpocock-skills:setup-matt-pocock-skills`: only to finish the instruction file.
- `mattpocock-skills:research`: when a decision needs facts from outside the repo.
- Once the scope is agreed: `mattpocock-skills:to-spec`, `mattpocock-skills:prototype`, then `mattpocock-skills:to-tickets`.

Skills are installed per device, so check that they are available.
