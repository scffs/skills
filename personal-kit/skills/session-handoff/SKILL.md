---
name: session-handoff
description: >-
  Create or extract a compact, zero-slop context handoff when moving a task,
  PR, audit, or incident between chats or between Antigravity and Codex.
  Preserves verified facts with exact references, verbatim user constraints,
  rejected approaches, and the exact next step.
---

# Session Handoff (Cross-Chat & Codex ↔ Antigravity)

Transfer working state cleanly between chats or tools without losing hard
constraints, re-litigating rejected ideas, or blurring verified facts with
guesses.

## When to Trigger

- Handing off an active task, PR, audit, or incident to a new chat or to the
  other tool (Antigravity ↔ Codex).
- Bootstrapping a new chat from an earlier Antigravity conversation UUID or
  Codex session file.
- Resetting a long conversation before context drift sets in.

## Two Modes

### 1. Emit Mode (Current Session → Next Chat/Tool)
Check current repo state (`git branch --show-current`, `git status --short`, PR
number/URL if applicable) and distill the session into the 5-section handoff
block below.

### 2. Extract Mode (Past Session → Current Chat)
When given a conversation UUID or session file, read the transcript directly
before acting:
- **Antigravity**: `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`
  (read `transcript_full.jsonl` only for specific lines with `truncated_fields`).
- **Codex**: the referenced `.jsonl` under `~/.codex/sessions/`.

Extract the 5-section block below, verify current git state if in a repo, and
proceed with the next step (or confirm if ambiguous).

## Handoff Template

Use this exact 5-part structure. Keep it tight (~40–60 lines unless spanning
multiple repos/PRs):

```markdown
### 1. Цель и текущий статус
- **Цель:** <1–2 предложения>
- **Состояние:** repo `<name>`, branch `<branch>` (base `<base>`), PR `#<num>` (если есть)
- **Затронутые файлы:** <краткий список путей>
- **Проверено:** <что реально запускалось и прошло>
- **Не проверено:** <что ещё не запускалось / открыто>

### 2. Проверенные факты
- <Факт с точным путём `path/to/file.py:42`, PR/commit или ссылкой на чат>
- **Гипотеза (не подтверждено):** <если есть непроверенная версия — помечать явно>

### 3. Жёсткие ограничения и запреты пользователя
- <Дословные ограничения и запреты: напр. «только данные из БД», «без новых миграций/логов/метрик», «не пушить», «без потери контекста»>

### 4. Отвергнутые варианты
- <Подход> — отклонено, потому что <1 строка причины>

### 5. Точный следующий шаг
- <Одно конкретное действие, файл или команда, с которой начать>
```

## Quality Rules

- **Facts vs hypotheses**: Never present an inference or unverified claim under
  facts; label it explicitly as a hypothesis.
- **Verbatim constraints**: Preserve exact user prohibitions so the next agent
  cannot soften mandatory rules into optional ones.
- **No slop**: No chronological play-by-play, no raw terminal logs, no huge
  diffs, no pleasantries.
