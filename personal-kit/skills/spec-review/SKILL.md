---
name: spec-review
description: >-
  Independent read-only audit of a plan, spec, or git diff against the live
  session transcript using a fresh subagent with zero inherited confirmation
  bias. Catches dropped hard constraints, silently optionalized requirements,
  unrequested scope/infra creep, self-contradictions, and ambiguous wording
  before coding or opening a PR.
---

# Spec Review (Fresh-Eyes Transcript Audit)

The agent that wrote a plan or patch carries confirmation bias from its own
reasoning. Before coding a non-trivial plan or pushing a PR, spawn a **fresh,
read-only subagent** to compare the deliverable directly against the raw session
transcript.

## When to Trigger

Use in one of two modes:
- **Pre-code mode**: After aligning on a plan, spec, or technical approach and
  before editing files.
- **Pre-PR mode**: After implementation and before pushing, opening a PR, or
  merging (auditing `git diff` plus any drafted PR title/description).

Skip for trivial one-line edits where there is no multi-turn spec.

## How to Run

1. **Locate the active session transcript** (do not summarize it yourself—pass
   the exact path so the subagent reads primary evidence):
   - **Antigravity**: `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`
     (tell the subagent to read `transcript_full.jsonl` only for specific lines
     marked with `truncated_fields`).
   - **Codex**: the active session `.jsonl` under `~/.codex/sessions/`.
2. **Spawn a fresh read-only subagent** (never fork conversation history):
   - Give it only:
     - Mode (`pre-code` or `pre-PR`),
     - Exact transcript file path,
     - The plan/spec text (Pre-code) or the diff command/range such as
       `git diff origin/<base>...HEAD` + uncommitted diff + PR description (Pre-PR).
   - Instruct it to remain strictly **read-only** (no file edits, no commits).

## What the Subagent Must Hunt For

The subagent audits strictly for these five defect classes:

1. **Dropped hard constraints**: Explicit user requirements or prohibitions lost
   across turns (e.g. "only use data already in DB", "без потери контекста",
   "убрать подписи", exact time window, strict scope limits).
2. **Optionalized requirements**: Mandatory behavior quietly downgraded to
   optional, best-effort, behind a flag, or fallback.
3. **Unrequested scope creep & infra**: Unapproved DB migrations, new tables or
   columns, extra routes/endpoints, new Prometheus/log/telemetry hooks, new
   connection pools, queues, or dependencies not asked for by the user.
4. **Self-contradictions**: Plan or diff contradicting earlier agent claims,
   settled user decisions, or verified codebase facts in the transcript.
5. **Ambiguous wording / hidden branches**: Underspecified phrasing in a plan or
   spec where an implementing agent could plausibly take the wrong branch.

## Subagent Output Contract

Require concise, evidence-backed findings only (zero praise, zero filler):

```markdown
- [BLOCKER | WARN] <defect-class>: <1-sentence summary>
  - Transcript: <turn/quote of user constraint or verified fact>
  - Deliverable: <plan section or file:line in diff>
  - Impact: <what breaks or violates intent>
```

If no real mismatches exist, return exactly:
`PASS — no transcript mismatches found.`

## Resolution Loop

1. **Verify findings**: Main agent checks each reported issue against the actual
   code/transcript and discards any false positives.
2. **Fix settled violations directly**: If the finding is a clear violation of
   an already-explicit user constraint (e.g. unrequested logging hook, dropped
   filter), fix the plan or code immediately without re-asking.
3. **Escalate only genuine ambiguities**: If a finding exposes an unresolved
   trade-off or contradiction that requires a user decision, ask **only** the
   blocking questions using `grilling-lite` format (max 3–4 questions).
4. **Report concisely**: State what was caught and fixed (or that the audit
   passed clean) before proceeding to implementation or PR push.
