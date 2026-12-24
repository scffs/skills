---
name: adversarial-pr-review
description: >-
  Run an independent multi-lens adversarial review of a PR, branch, or stack of
  PRs using parallel read-only subagents with distinct prompts (Security
  Red-Team, Concurrency & SRE, Product & Contract, and Test-Mutation & No-Slop).
  Use before merging non-trivial PRs or after fixing review comments to catch
  bugs that single-pass reviews miss.
---

# Adversarial PR Review

A single reviewer (or the agent that wrote the patch) develops tunnel vision
around the diff's stated intent. Splitting the audit across fresh, read-only
subagents with distinct adversarial prompts catches subtle bugs that general
reviews routinely miss.

Skip this for trivial one-file edits; use it for non-trivial PRs, security or
billing changes, stateful async UI, or batches of PRs before final sign-off.

## 1. Resolve Scope & Pick Lenses

Resolve the diff range (`<base>...HEAD`) for each target PR or branch, and
select only the lenses that match what the diff actually touches (typically 2–4
lenses; skip irrelevant lenses to keep the review lean):

| Lens | Run when the diff touches | Focus |
|---|---|---|
| **Security Red-Team** | Auth, tokens, sessions, SSRF/URL fetching, sandboxes/iframes, uploads, permissions, public shares | Active attacker mindset: bypasses, origin-less auth header leaks, cross-identity revocation after merges, prototype/DOM spoofing, redirect/IPv6/encoding bypasses, aggregate DoS caps. |
| **Concurrency & SRE** | Async locks, retries, cancellation, background tasks, caches, timers, multi-tab storage, reactive effects | Chaos/production mindset: TOCTOU budget races, stuck locks without bounded timeouts, masked `CancelledError`, partial cleanup on failure, lazy/dynamic-mount reactive overwrites, restricted-storage exceptions. |
| **Product & Contract** | Pricing/billing/quotas, multi-step workflows, BE↔FE↔Mobile schemas, webhooks/bots, user-facing flows | User & math mindset: formula monotonicity, estimate/reserve/guard/charge unit parity, cross-layer contract drift, real input variants (Unicode whitespace, empty/max inputs, forwarded/quoted payloads, public-share views). |
| **Test-Mutation & No-Slop** | Any non-trivial PR or refactor | Brutal skeptic mindset: *"If I break this production line, which test fails?"* Over-mocked harnesses disabling real classifiers, assertions inside caught `except Exception:`, test-only prod plumbing, dead wrappers/fields, static-scanner/CI traps (complexity, duplicate literals, security hotspots, commit/comment linters), cross-PR merge collisions. |

## 2. Launch Fresh Read-Only Subagents in Parallel

Spawn one read-only subagent per selected lens with no shared conversation
history. Each prompt must:
- assign that single lens's persona and concrete attack/failure checklist;
- provide exact repo/worktree paths, base refs, and `git diff --no-ext-diff <base>...HEAD` commands;
- require reading full surrounding files (callers, callees, sibling entrypoints), not just diff hunks;
- forbid editing files, pushing, or commenting externally;
- require returning **only confirmed, verified findings** (or explicitly stating a target is clean) using this format:

```markdown
- [CRITICAL | HIGH | MEDIUM] <short title>
  - Location: `path/to/file:line`
  - Repro / Interleaving: <exact concrete sequence that breaks>
  - Minimal fix: <smallest clean fix>
```

## 3. Triage, Verify, and Fix

1. **Deduplicate and verify**: Read the cited `file:line` for every reported
   finding before accepting it. Drop speculative or false-positive items.
2. **Fix real defects cleanly**: Apply minimal fixes for confirmed bugs,
   security holes, concurrency hazards, mutation-blind tests, and CI traps
   (keeping `pre-pr-reality-check` and `no-slop-refactoring` invariants intact).
3. **Re-run checks**: Run targeted tests, typechecks, linters, and merge-tree
   checks on every modified branch before shipping.
4. **Report concisely**: Summarize only the confirmed bugs fixed and any
   concrete remaining risks or cross-PR merge order constraints.
