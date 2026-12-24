---
name: no-slop-writing
description: >-
  Draft, rewrite, or shorten text other people will read: Telegram/Slack
  messages, Notion pages, status reports, PR descriptions, stakeholder updates.
  Use when asked to "убери слоп", "напиши коротко", "перепиши без воды", or
  "сообщение команде/в телегу".
---

# No-Slop Writing

Write the way a colleague would explain it in person: the main point first, in
plain words, then only the details this reader needs.

## Rules

- Start with the outcome or decision, not with how the work went.
- Pick details for the reader. People outside the code need the effect on users,
  dates, and blockers, not file paths or debug history. Engineers need causes,
  numbers, and trade-offs.
- Say each thing once. Don't add a summary or "Примечания" that repeats the text.
- Mention tests or risks only if they change what the reader should do or how
  much they can rely on the result. For a risk, say what can fail and what
  happens then.
- When replying to feedback, answer the point itself. If you disagree, say so
  plainly and give the reason, without lecturing or making excuses.
- Cut phrases that carry no information, such as "стоит отметить", "в рамках
  данного", "комплексный подход", "it is worth noting".
- Add headers only when the text is long enough to need them, the user asks, or
  the repo's PR template requires them.
- Keep the format, length, and time window the user asked for. "За всё время"
  must not turn into "за день".
- Keep numbers, dates, and caveats when shortening. If something is unknown, say
  so in one phrase.

## Examples

Message to the team:

> **Было:** В рамках задачи по улучшению экспорта была проведена комплексная
> работа: обновлён `export_service.py`, добавлены 14 тестов, все проверки
> пройдены. Стоит отметить, что теперь большие презентации скачиваются корректно.
>
> **Стало:** Презентации больше 50 слайдов снова скачиваются, раньше экспорт
> падал по таймауту. Выкатим завтра.

Reply to feedback:

> **Было:** Спасибо за ценное замечание! Однако важно подчеркнуть, что данное
> решение было принято осознанно с учётом множества факторов.
>
> **Стало:** Я бы оставил как есть: без кэша страница открывается 4 секунды
> вместо одной. Если важнее свежие данные, могу сократить кэш до минуты.

The facts in "Стало" must come from the user or the work itself. If a number or
date is missing, leave it out or ask; don't invent one.
