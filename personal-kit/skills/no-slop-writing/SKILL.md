---
name: no-slop-writing
description: >-
  Use this skill when drafting, rewriting, or tightening Telegram/Slack messages
  to teammates, Notion updates or specs, daily/weekly status reports, PR
  descriptions, or stakeholder writeups—especially when asked to remove fluff
  ("убери слоп", "напиши коротко", "перепиши без воды", "сообщение команде/в телегу").
---

# No-Slop Writing

Write direct, human, audience-appropriate text with zero filler, zero repetition, and zero AI template bloat.

## When to Trigger

Apply this skill when:
- Drafting or editing messages for Telegram, Slack, Notion, or email to teammates or stakeholders.
- Writing daily/weekly summaries, status updates, incident notes, specs, or PR descriptions.
- The user asks to shorten, de-slop, or rewrite text ("убери слоп", "напиши коротко", "перепиши без воды", "сообщение команде/в телегу").

## Core Rules

### 1. Lead With the Point or Product Impact
Open with the decision, outcome, or user-visible change—never with a chronological process log, file list, or test-run report.
- Mention checks/tests only briefly when they materially affect confidence; never dump test counts, linter names, or command lists unless asked.
- State risks only when a concrete risk exists (what can fail and what happens). If there are none, omit risks entirely.

### 2. Match the Audience
Calibrate technical depth to the reader:
- **Product, team, stakeholders**: keep user impact, timelines, blockers, and decisions; strip internal file paths, table names, implementation trivia, and debug history.
- **Engineering reports & PRs**: keep exact numbers, root causes, concrete trade-offs, and relevant constraints; still cut narrative filler.

### 3. Zero Duplication
Say each fact once in its best place.
- Never restate the same point across a TL;DR, bullet list, and trailing "Примечания / Notes" section.
- Cut trailing notes that merely rephrase or hedge what was already stated above.

### 4. Calm, Neutral, Non-Defensive Tone
Write plainly like a senior colleague:
- No defensive pushback, lecturing, or passive-aggressive "оспаривание" when replying to feedback or questions.
- No corporate or AI filler clichés: "стоит отметить", "в рамках данного", "комплексный подход", "ключевые инсайты", "важно подчеркнуть", "it is worth noting", "delve into", "comprehensive solution".
- Explain consequences directly—no metaphors, no hype, no bureaucratic phrasing.

### 5. No Boilerplate Template Headers
Never emit canned review/report headers unless explicitly requested:
- Forbidden by default: `Evidence`, `Blast Radius`, `Merge Danger`, `Door`, `Before/After`, and their Russian equivalents (`Доказательства`, `Радиус поражения`, `До/После`, etc.).
- Do not invent extra sections just to look structured. For most updates and PRs, 1–3 short paragraphs or a tight list is enough.

### 6. Strict Format and Scope Obedience
Follow the user's requested shape and boundaries verbatim:
- If asked for "по пунктам", output concise bullets—not an essay with a preamble and outro.
- Preserve exact scope and time windows (e.g. "за всё время", not silently narrowed to "за день").
- Respect target length without padding or adding unsolicited commentary.

### 7. Preserve Facts and Constraints
Tightening prose means cutting words, never cutting truth:
- Keep every hard number, date, metric, caveat, and explicit user constraint intact.
- Do not smooth over uncertainty—state unknowns plainly in one phrase.

## 30-Second Self-Check Before Sending

Run this pass on your draft before outputting it:
1. **First sentence**: Does line 1 state the main point or product impact instead of setup/process?
2. **Audience fit**: Would the intended reader care about every technical detail left in?
3. **One pass for duplication**: Does any note, summary, or closing line repeat an earlier bullet? Delete it.
4. **Tone & clichés**: Is the tone calm and matter-of-fact, with zero AI/corporate filler or defensive phrasing?
5. **No template bloat**: Are all unrequested headers (`Evidence`, `Blast Radius`, `Before/After`, empty `Risks`, test logs) gone?
6. **Format & facts**: Does the output match the requested format, scope/window, and length while keeping every exact number and constraint?
