---
name: no-slop-refactoring
description: >-
  Use this skill when moving modules, refactoring imports, adding architecture
  lint rules, or reviewing diffs for AI-generated refactoring slop—such as
  one-line backwards-compatibility re-export shims, redundant barrel/wrapper
  indirection, hyper-specific hardcoded pair lint rules instead of general
  layered invariants, and speculative compatibility layers for unmerged code.
---

# No-Slop Refactoring

A practical checklist for keeping refactors, module moves, and architecture
rules direct and clean—without leaving behind compatibility shims, pointless
indirection, or brittle one-off linter rules.

## When to Trigger

Apply this skill when:
- Moving, renaming, or splitting files, modules, or packages inside a monorepo.
- Reviewing a refactor PR or your own `git diff` before committing.
- Adding or updating architecture / import-boundary linter rules (e.g.
  `dependency-cruiser`, ESLint `no-restricted-imports`, `import-linter`,
  `cargo-deny` / workspace boundaries).
- Tempted to add a re-export, wrapper, alias, or fallback "for backwards
  compatibility" during an internal change.

## What to Keep / Do Not Break

Before deleting shims or flattening indirection, verify what is a **real**
boundary:
- **Published external contracts**: Package entrypoints referenced by external
  consumers (`package.json` `exports`, published crate `lib.rs`, public SDKs),
  versioned HTTP/RPC/OpenAPI schemas, and persisted storage/wire formats.
- **Intentional module facades**: A single, deliberate public entrypoint for a
  package or feature slice whose purpose is to hide private internal files
  (especially when enforced by architecture linters).
- **Runtime semantics & gates**: Deleting shims and updating callers directly
  must preserve behavior and pass all typechecks, tests, and linters without
  disabling or weakening any lint rule.

## Anti-Slop Rules

### 1. No One-Line Re-Export Shims After Internal Moves

When you move or rename a module inside a monorepo where you control all
callers, leaving the old file behind as a one-line `export * from ...` or
`pub use ...` stub creates dead paths, split imports, and permanent clutter.

**Rule**: Update every in-repo caller directly to the new canonical path,
delete the old file, and remove any directory that becomes empty.

**Bad:**
```ts
// client/src/features/old-dir/formatPrice.ts  <-- left behind "for compatibility"
export { formatPrice } from "../../shared/format/price";
```

```rust
// server/src/old_module.rs  <-- left behind after moving to domain::pricing
pub use crate::domain::pricing::*;
```

**Good:**
```ts
// Delete client/src/features/old-dir/formatPrice.ts (and old-dir/ if empty).
// Update callers directly:
import { formatPrice } from "../../shared/format/price";
```

```rust
// Delete server/src/old_module.rs and its `mod old_module;` declaration.
// Update callers directly:
use crate::domain::pricing::calculate_fee;
```

---

### 2. No Redundant Barrels or Pass-Through Wrappers

Adding an `index.ts` / `mod.rs` re-export chain or a 1:1 wrapper function that
only forwards arguments adds jump-to-definition hops, obscures ownership, and
often triggers circular dependencies or bundle bloat—without establishing a
real abstraction boundary.

**Rule**: Only keep a barrel or wrapper when it defines a genuine public module
boundary, hides private internals, or enforces a domain invariant. Otherwise,
import from the owning module directly and inline 1:1 pass-through wrappers.

**Bad:**
```ts
// features/orders/utils/index.ts  <-- re-exports a single helper for no reason
export { parseOrderId } from "./parseOrderId";

// features/orders/helpers.ts  <-- 1:1 pass-through wrapper
import { parseOrderId } from "./utils";
export function getOrderId(raw: string): string {
  return parseOrderId(raw);
}
```

**Good:**
```ts
// Import the owning module directly; delete redundant barrel & wrapper.
import { parseOrderId } from "./parseOrderId";
```

---

### 3. General Layered / FEOD Invariants Over Hardcoded Pair Rules

Hardcoding a file-to-file or module-to-module denylist (`A cannot import B`) in
an architecture linter only patches the single bug you just fixed. It rots as
soon as a file is renamed and fails to protect future sibling modules.

**Rule**: Encode the underlying architectural invariant—layered direction,
FEOD / feature-slice isolation, or domain-vs-adapter boundaries—using patterns
or layer tags so the rule protects both existing and future code.

**Bad:**
```js
// .dependency-cruiser.cjs  <-- brittle pair rule for one past incident
{
  name: "no-chart-importing-portfolio-store",
  from: { path: "^src/features/chart/ChartView\\.tsx$" },
  to: { path: "^src/features/portfolio/store\\.ts$" },
}
```

**Good:**
```js
// .dependency-cruiser.cjs  <-- general invariant protecting all features
{
  name: "no-cross-feature-internal-imports",
  from: { path: "^src/features/([^/]+)/" },
  to: {
    path: "^src/features/(?!$1/)[^/]+/(?!index\\.ts$)",
  },
}
```

---

### 4. No Speculative Compatibility Shims for Unmerged or Hypothetical Code

Adding dual-path imports, fallback aliases, deprecated-on-arrival fields, or
`// keep for backwards compatibility` stubs for unmerged PRs, hypothetical
future callers, or unreleased internal refactors creates instant tech debt.

**Rule**: Write the clean, direct implementation for the callers that actually
exist today. Add compatibility layers only when a live external consumer or
persisted data format requires a migration window—and document the removal
condition when you do. Never leave "legacy format / kept for backwards
compatibility" comments justifying speculative fallbacks for internal code that
has no live legacy producer.

**Bad:**
```ts
// Keeping old prop name alongside renamed prop in an internal component
// "in case another branch still passes `onSelect`"
type Props = {
  onChange?: (id: string) => void;
  /** @deprecated use onChange */
  onSelect?: (id: string) => void;
};
```

**Good:**
```ts
// Update all in-repo call sites in the same change; keep one clean prop.
type Props = {
  onChange: (id: string) => void;
};
```

---

### 5. No Fake Sentinel Returns Across Disjoint Domain Branches

Forcing a branch to return a dummy `0`, `""`, or `[]` for a concept that does not exist in its domain (or letting it fall through a no-op tail) just to unify an `if/else` hides domain invariants and misleads readers.

**Rule**: Return `None` and exit early when a branch does not participate in the follow-up concept. Keep each domain branch honest about its types and outcomes.

**Bad:**
```python
if org_id is not None:
    used_credits = await record_org_invoice(...)  # orgs are invoiced directly, always returns 0
else:
    used_credits = await record_personal_usage(...)
if used_credits > 0:
    await deduct_credit_quota(used_credits)
```

**Good:**
```python
if org_id is not None:
    await record_org_invoice(...)
    return

used_credits = await record_personal_usage(...)
if used_credits > 0:
    await deduct_credit_quota(used_credits)
```

---

### 6. No Parallel Duplicate Methods, State Plumbing, or Test Boilerplate

Refactors often leave behind "second-order slop" inside the diff itself: a new method duplicating an existing one, a transient tracker/flag threaded through inner helpers, or copy-pasted test scaffolding.

**Rule**:
- **Merge overlapping methods/validators**: When adding a richer method or micro-validator (`check_with_total`, `parse_positive_int`), check whether it overlaps an existing sibling in the same module or PR and fold them into one canonical implementation.
- **Keep state handling at the caller**: Do not thread a mutable tracker argument (`accumulator`) or boolean flag tuple (`(data, was_transformed)`) through multiple helper layers when the caller can observe yielded values or reset state directly.
- **Trim test ceremony and forbid test-only production plumbing**: Delete 1:1 wrappers around test factories, extract repeated `try/finally` context-reset blocks, reuse existing test engines/connections, and use fixed deterministic dates instead of wall-clock `datetime.now()` rollover branches. Do not keep extra production structures, monotonic tokens, unreachable guards, redundant single-item SQL branches, or unread event/payload fields that exist solely to satisfy synthetic test resets or unit test assertions.

## Pre-Commit Self-Check

Run this check on your `git diff` before committing any refactor:
1. **No shim files**: Did I add or leave any 1-to-5 line file that only
   re-exports from another internal path (`export * from`, `pub use`,
   `from ... import`)? If so, update callers and delete it.
2. **No empty directories**: After deleting moved files, are any now-empty
   directories left behind? Remove them.
3. **No pass-through wrappers**: Did I introduce any function, type alias, or
   barrel whose sole body is forwarding to one other symbol without hiding a
   real boundary or invariant? Inline or delete it.
4. **General lint rules**: Does every new architecture/dependency rule express
   a general layer or module-boundary invariant rather than a hardcoded
   `A -> B` file pair?
5. **No speculative compatibility or legacy-excuse comments**: Is every remaining alias, fallback, or
   deprecated parameter justified by a real external consumer or persisted
   contract—not a hypothetical or unmerged caller—and free of speculative
   "legacy / backwards compatibility" comments?
6. **No fake sentinel returns, duplicate paths, or test-only prod plumbing**: Does every branch return only domain-meaningful values (early return instead of dummy `0`), with no parallel duplicate methods/validators, unnecessary state/flag plumbing, unreachable single-item branches, or unread payload fields kept only for tests?
7. **Lean tests & clean verification**: Are test diffs free of 1:1 factory wrappers, copy-pasted setup boilerplate, and unnecessary `datetime.now()` branches, and do all typechecks, linters, and tests pass without disabling rules or adding suppressions?
