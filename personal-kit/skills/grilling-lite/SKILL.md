---
name: grilling-lite
description: >-
  Agree on the approach before coding a non-trivial feature, redesign, or A/B
  test: read the code first, then ask one or two short rounds of questions and
  write down the decisions and what is out of scope. Use for "го погрумим",
  "давай обсудим", "давай прикинем подход", or when a wrong guess would mean
  noticeable rework.
---

# Grilling Lite

Settle the decisions that would be expensive to change later, then write down
what was agreed. Skip this for simple bug fixes and tasks that are already fully
specified.

## 1. Read the code first

Read the repo's rules (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`) and the
modules the task touches. Find out how the project already handles what you need:
database access, dependency injection, endpoints, feature flags, analytics.

Don't ask the user anything the code, config, or git history can answer. Don't
suggest a tool the project doesn't use when it already has one for the job.

## 2. Ask

Ask only questions whose answers change behavior, contracts, or architecture.
Decide smaller things yourself from the repo's conventions. One round of up to
four questions is usually enough; use a second only if the answers open a new
decision.

Use this format:

```markdown
### 1. <Короткий заголовок>
- **Вопрос:** <один конкретный вопрос>
- **Почему важно:** <что нашлось в коде и что придётся переделывать, если ошибёмся>
- **Варианты:**
  - A) <вариант>
  - B) <вариант>
- **Рекомендация:** <вариант и причина в одном предложении>
```

Then stop and wait for the answers. Don't edit files in the meantime.

## 3. Write down the agreement

- **Цель:** one or two sentences.
- **Решения:** what was chosen, including anything notable you decided yourself.
- **Чего НЕ делаем:** things this task could realistically pull in but shouldn't,
  such as a migration, a new endpoint, extra metrics, or a nearby refactor. List
  only what applies to this task.
- **План:** the files or steps, in order.

If the user already asked for the implementation and the answers settled
everything, start coding after the summary. If they only wanted to discuss, or
the summary contains a decision they haven't seen, wait for their go-ahead.

Keep the summary in the chat. If it needs a file, put it outside the repo unless
the user asks otherwise. For a plan that took many turns to agree on, run
`spec-review` in pre-code mode before editing code.
