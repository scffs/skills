---
name: grilling-lite
description: >-
  Lightweight pre-coding alignment for non-trivial features, redesigns, A/B
  tests, or "го погрумим" / "давай обсудим" requests. Performs silent read-only
  codebase research first, runs 1–2 short rounds of structured decision
  questions (max 3–4 per round), locks explicit "Чего НЕ делаем" boundaries,
  and outputs a crisp agreement summary without ticket ceremony.
---

# Grilling Lite

Fast, code-grounded alignment before writing code. No ticket bureaucracy, no
endless discovery loops, and no asking the user facts already visible in the
repository.

## When to Trigger

Use before implementation on:
- Non-trivial features, architectural changes, UI/UX redesigns, or A/B tests.
- Requests like "го погрумим", "давай обсудим", or "давай прикинем подход".
- Any task where picking the wrong branch would cause noticeable rework.

Skip for straightforward bug fixes or tasks whose scope and behavior are already
fully specified.

## Step 1 — Silent Read-Only Research First

Before asking a single question, inspect the relevant codebase silently:
- Read repo conventions (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`) and nearby
  modules.
- Verify actual stack and patterns: DB schema/ORM, IoC/DI wiring, existing
  endpoints, feature flags, and analytics/tracking (e.g. do not propose
  Amplitude when the repo uses ClickHouse/Metrika; do not invent new layers
  when direct propagation matches existing code).
- **Hard rule**: Never ask the user about facts you can verify from code, git
  history, or config.

## Step 2 — 1–2 Short Decision Rounds (Max 3–4 Questions per Round)

Ask only high-leverage questions whose answer materially changes behavior,
contracts, or architecture. Aim for **1 round** (at most **2**); settle minor
details yourself using repo conventions.

Format **every** question with these exact five fields:

```markdown
### 1. <Короткий заголовок>
- **Вопрос:** <один конкретный вопрос>
- **Почему спрашиваю:** <привязка к найденному коду или ограничению задачи>
- **Что будет, если не решить сейчас:** <конкретный риск или переделка>
- **Варианты:**
  - A) <вариант 1>
  - B) <вариант 2>
  - C) <вариант 3 (если нужен)>
- **Рекомендация:** <выбранный вариант + 1 предложение почему>
```

## Step 3 — Lock Explicit Boundaries (Границы)

Always surface and lock a short **Чего НЕ делаем** block before coding so scope
cannot quietly expand mid-implementation:
- No unrequested DB migrations, tables, or columns.
- No extra routes, endpoints, or background jobs.
- No unrequested telemetry, Prometheus metrics, or extra logging hooks.
- No adjacent refactoring outside the agreed files/scope.
- Plus any task-specific exclusions agreed with the user.

## Step 4 — Concise Agreement Output

Once decisions are confirmed, output a compact summary:
1. **Цель** (1–2 sentences)
2. **Принятые решения** (bullet list of locked choices)
3. **Чего НЕ делаем** (explicit boundary list)
4. **План реализации** (short file/step list)

Storage rule:
- Do not commit or leave ad-hoc spec/planning files inside the repository. If
  saving a working spec locally, place it outside the repo per user rules.
- For complex or multi-turn specs, run `spec-review` (Pre-code mode) before
  editing code.
