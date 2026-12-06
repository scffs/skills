# Global rules

- **Tiered external-action autonomy**:
  - **Low-risk (allowed without per-branch confirmation when the user asks to ship/open PRs or invokes `ship-pr`)**: pushing new or non-default feature branches without `--force` (always letting pre-push hooks pass; never `--no-verify`) and opening **Draft PRs** (`gh pr create --draft`).
  - **High-risk (strictly require explicit user approval for that exact action in the current conversation; a yes covers only that one action)**: pushing to `main`/`develop`/`release/*`, any `--force` push, merging PRs, replying to review comments, posting PR/issue comments, editing existing PR titles/descriptions, sending external messages, or mutating production.
- Do not add or merge unused code (code nothing calls or runs). Deliver what the issue or task actually asks for, not standalone scripts or tooling around it unless something will run them (a recipe, CI step, or documented workflow).
