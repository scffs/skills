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
