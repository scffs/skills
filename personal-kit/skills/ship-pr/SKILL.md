---
name: ship-pr
description: >-
  Run the full safe shipping loop for one or more verified feature branches
  (rebase on base, pass pre-push hooks, push non-default branch, open Draft PR)
  without stopping for per-branch "yes" confirmations.
---

# Ship Feature Branch as Draft PR

Execute the end-to-end delivery loop for verified work without prompting for
per-branch confirmation, while keeping destructive and social GitHub actions
strictly gated.

## Allowed Automatically (Once Invoked)

1. Rebase the feature branch onto the latest remote base (`origin/develop` or
   `origin/main` as configured by the repo).
2. Run all required local checks and `git push -u origin <feature-branch>`
   without `--no-verify` (always let pre-push hooks such as `hk pre-push` pass).
3. Open a **Draft PR** (`gh pr create --draft`) with a concise plain-language
   description, following any commit or PR title rules defined in the target
   repository's own `AGENTS.md`.
4. Clean up temporary worktrees after pushing.

## Hard Guardrails (Never Do Without Explicit Per-Action Approval)

- Never push directly to `main`, `develop`, or `release/*`.
- Never use `--force` / `--force-with-lease` on a shared branch or `--no-verify`.
- Never merge PRs (`gh pr merge`), post PR/issue comments, reply to reviewers,
  or edit existing PR titles/descriptions.
- Never mutate production or send external messages.

## Workflow Checklist

1. Confirm working tree is clean and commit targets a non-default feature branch.
2. Fetch and rebase cleanly on the repo's base branch (stop and report if a
   non-trivial conflict appears).
3. Run required linters, typecheckers, and tests from the **same working
   directory and invocation form as CI** (e.g. `cd backend && ruff check .`
   rather than passing `--config backend/pyproject.toml` from repo root) so
   `first-party` import sorting, `src` paths, and `exclude` patterns match CI.
4. If the branch adds or modifies a DB migration, run the linear-head /
   migration check (`alembic heads` and any repo migration script) against the
   freshly fetched base branch right before pushing.
5. Push with full hooks passing; if a hook catches a real bug, fix it, amend or
   commit cleanly, and re-run the push.
6. Create the Draft PR (`gh pr create --draft --base <base> --head <branch>`).
7. Remove temporary worktrees and report the PR URL(s) concisely.
