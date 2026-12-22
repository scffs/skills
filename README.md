# skills

Personal Antigravity plugin repository containing project-independent global rules and skills.

## Structure

```text
personal-kit/
├── plugin.json                 # Plugin manifest
├── rules/
│   └── AGENTS.md               # Global project-independent rules (always on when enabled)
└── skills/
    └── <name>/
        └── SKILL.md            # On-demand skills
```

## Skills

| Skill | Description |
| --- | --- |
| `grilling-lite` | Lightweight 1–2 round structured grilling (`grilling-v2` format) with upfront code research and explicit non-goals. |
| `idiomatic-rust-backend` | Strip accidental complexity and boilerplate from Rust backend services and SQL repositories. |
| `no-slop-refactoring` | Eliminate AI-generated refactoring slop (one-line compatibility shims, redundant wrappers, stale re-exports). |
| `no-slop-writing` | Anti-slop editing and drafting for team messages, Notion updates, and reports. |
| `pre-pr-reality-check` | Adversarial pre-PR and pre-QA audit checklist for boundary blind spots, DB/event-loop hazards, and billing drift. |
| `session-handoff` | Structured context handoff brief across Antigravity chats and Codex ↔ Antigravity. |
| `ship-pr` | Run the full safe shipping loop for verified feature branches (rebase, hooks, push, Draft PR). |
| `spec-review` | Fresh-subagent check of session transcript against plan/spec or git diff to catch dropped constraints and scope drift. |

## Registration

Registered in `~/.gemini/config/plugins.json`:

```json
{
  "entries": [
    {
      "path": "~/Documents/work/skills"
    }
  ]
}
```
