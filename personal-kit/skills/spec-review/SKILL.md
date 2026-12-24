---
name: spec-review
description: >-
  Have a fresh read-only subagent compare a plan or git diff with what the user
  actually asked for in the session log. Finds lost requirements, requirements
  quietly made optional, and unrequested additions. Use after agreeing on a
  non-trivial plan and before coding, or before opening a PR.
---

# Spec Review

The agent that wrote a plan or patch tends to miss its own omissions. Give the
result and the raw session log to a subagent that hasn't seen the conversation,
and have it compare the two.

There are two modes:
- **Pre-code:** check the plan before editing files.
- **Pre-PR:** check the diff and the drafted PR description before pushing.

Skip it for small edits where the request fits in one message.

## 1. Find the session log

Pass the subagent the path to the log, not your summary of it.

**Antigravity:** `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`.
User messages have `type: "USER_INPUT"`. For lines marked with
`truncated_fields`, read the same step in `transcript_full.jsonl`.

**Codex:** a `.jsonl` file under `~/.codex/sessions/YYYY/MM/DD/`. The folder is
the date the session started, which may be days ago. Don't take the newest file:
it often belongs to a subagent. Instead:
1. Search the folder for a distinctive phrase from the user's messages in this
   conversation.
2. Look at the first line of each match (`session_meta`). Drop files where
   `payload.parent_thread_id` is set, and check that `payload.cwd` fits this
   project.

User messages have `payload.type: "message"` and `payload.role: "user"`. Some of
them are injected text, such as `AGENTS.md` or skill contents, not the user's
own words.

**OpenCode** (including T3 Code threads that run on it): export the session to a
temporary file outside the repo:

```sh
opencode session export "$OPENCODE_SESSION_ID" > <temp-dir>/session.json
```

Run this yourself before starting the subagent, because its own
`OPENCODE_SESSION_ID` points to a different session. User messages are the items
in `messages` with `type: "user"`; their text is in `text`. Delete the file after
the review, since it can contain secrets from command output.

If you can't identify the log with confidence, tell the user and don't run the
review on a guess.

## 2. Start the subagent

Start it without the conversation history. Give it:
- the mode and the log path, with the notes above on finding user messages;
- the plan text, or for pre-PR the output of `git diff origin/<base>...HEAD`,
  any uncommitted changes, and the PR description;
- the two sections below;
- an instruction not to edit files or commit.

## What to check

Logs can be several megabytes. Extract all user messages first and read them in
order, then open other parts of the log only to check a specific point.

A later decision by the user replaces an earlier one. Don't report a requirement
the user has since changed or dropped. An agent's suggestion counts as agreed
only if the user accepted it.

Look for:
1. **Lost requirement:** the user asked for or ruled out something, and the
   result doesn't reflect it.
2. **Made optional:** something required became best-effort, a fallback, or
   hidden behind a flag.
3. **Unrequested addition:** a migration, endpoint, metric, log, queue, or
   dependency that nobody asked for and the task doesn't need.
4. **Contradiction:** the result conflicts with a decision or a verified fact in
   the log.
5. **Ambiguity** (pre-code only): wording that could lead to two different
   implementations.

## What to return

```markdown
- [BLOCKER | WARN] <type>: <one sentence>
  - Log: <quote and its timestamp or step>
  - Result: <plan section or file:line>
  - Impact: <what goes wrong>
```

`BLOCKER` means the result breaks an explicit request or decision. `WARN` means
it is probably unintended, but the log doesn't settle it.

If nothing is wrong, return `PASS`.

## 3. Act on the findings

1. Check each finding against the log and the code, and drop the wrong ones.
2. If the user's request is clear, fix the plan or code without asking again.
3. If it needs the user's decision, ask using the question format from
   `grilling-lite`.
4. Tell the user briefly what was found and fixed, or that nothing was.
