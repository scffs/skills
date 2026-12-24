---
name: pre-pr-reality-check
description: >-
  Adversarial pre-PR and pre-QA audit checklist for catching bugs that mocked
  unit tests and narrow module reviews miss: boundary/sibling-entrypoint blind
  spots, DB type and event-loop hazards, estimate/reserve/guard/billing drift,
  async UI hook state & cache leaks, and cross-PR schema sync traps. Use before
  opening PRs or handing a branch to QA.
---

# Pre-PR Reality Check

Mocked unit tests prove internal logic against your assumptions, not against the
real system. Run this adversarial checklist before opening a PR or sending a
branch to QA whenever a change touches API boundaries, billing/quotas, async
caching, or multi-step workflows.

## When to Trigger

Apply this skill before committing or handing off to QA when:
- Modifying cost/quota estimation, reservation, guards, retries, or billing.
- Adding or changing HTTP/RPC query or body parameters, DB indexes/migrations, or row-lock ordering.
- Building or patching frontend async data hooks, debounced fetches, or
  module-level caches.
- Splitting a feature (BE + FE, or DB index + query) across multiple PRs.
- All your tests pass using mocks (`pricing=0`, fake DB sessions, stubbed flags)
  and you have not yet tested against the real runtime.

---

## 1. Map Sibling Entrypoints & Adjacent Boundaries (No Tunnel Vision)

Never audit only the file named in the bug report. Before designing a fix, trace
one hop **upstream**, one hop **downstream**, and all **siblings**:

- **Sibling entrypoints & symmetric domain branches**: If you fix retry/billing/locking/validation in `create`,
  check `edit`, `add`, `regenerate`, and batch variants in the same service, plus symmetric domain branches
  (`B2B` vs `B2C`, `company` vs `personal`, `unary` vs `stream`).
  Extract one shared validated helper instead of patching only the incident path.
- **Row-lock & FK ordering**: When reordering an `INSERT` relative to `SELECT ... FOR UPDATE` on a parent table referenced by a foreign key, verify row-lock mode compatibility (`INSERT` takes `FOR KEY SHARE`, which conflicts with `FOR UPDATE` and deadlocks under concurrency, whereas `FOR NO KEY UPDATE` is compatible) with a real concurrent DB test.
- **Active feature flags & outer wrappers**: Check which feature flags are
  enabled in staging/prod (`*_ENABLED`, memory limits, middleware, outer agent
  or gateway billing loops) and how they transform, re-send, or separately bill
  inputs around your module.
- **Cross-identity & public-view boundaries**: When revoking sessions or tokens
  across accounts that can be merged or linked, check every associated identity
  (primary and legacy/service identifiers) across all sibling auth providers.
  When restricting download or action links behind auth, check unauthenticated
  or public share views too, and attach `Authorization` headers only after
  validating the parsed URL's `origin` and path prefix—never a bare substring
  match like `.includes('/api/')`.
- **All input variants**: Check every union/enum variant of inputs your code
  reads (e.g. referenced/linked attachments, non-text binaries, spreadsheets,
  failed-parse records, empty lists), not just the single file type from the
  repro steps.

## 2. Reject Mock-Only Confidence (Test Real Boundaries Before QA)

Unit tests with fake sessions and zeroed constants will never catch runtime
boundaries. Verify these explicitly before handing off to QA:

- **Database, domain & cross-layer bounds**: Every integer ID or numeric query
  param that reaches SQL must enforce the column's actual range at the API
  boundary (e.g. PostgreSQL `INTEGER` is signed `int32`: `1..2_147_483_647` ->
  HTTP 422, never HTTP 500 `value out of int32 range`). Also enforce runtime
  domain/model caps (clamp or reject user limits exceeding the active
  model/plan maximum) and verify UI input limits (`maxLength`, `maxItems`) do
  not exceed backend API schema bounds.
- **Mutation-check mocks, SQL & DDL assertions**: Never trust fake DB sessions or stubs
  that ignore query predicates—assert compiled SQL/filters (especially
  user/tenant ownership scoping) or test against a real/in-memory DB. Ask:
  *"If I delete this `WHERE` clause or drop this argument, which test fails?"*
  In caller tests, assert non-empty/non-default arguments are forwarded.
  Audit test harnesses for silent stubs that disable real classifiers or limits
  (e.g. mocking a detector to `False` across a whole suite or ignoring `max_size`
  in a download mock), never place `assert` / `raise` inside callbacks whose
  exceptions are caught by production `except Exception:` (record a flag and
  assert after the call returns), and test browser event guards with real
  trusted user-gesture flows rather than only synthetic `.click()`.
  For `EXPLAIN` / index tests, never hand-write a separate SQL copy of the production query—capture or compile the actual SQL emitted by the production function so the test fails if the predicate is missing in production code. For migration tests, render `upgrade()` and `downgrade()` into separate buffers and assert real reflected DDL (`pg_get_indexdef` / `inspect.get_indexes`), since `alembic.autogenerate.compare_metadata` ignores `postgresql_include` and `postgresql_where`.
- **Aggregate budgets, threadpool isolation & bounded locks**: Limiting one
  fetched item (e.g. max bytes per image) does not prevent request-level OOM or
  CPU DoS. Enforce a concurrency-safe total byte and item budget per request
  (reserving in-flight bytes before awaiting I/O to avoid TOCTOU RAM spikes, and
  charging downloaded bytes even when validation rejects the payload).
  Deduplicate repeated CPU-heavy parsing of the same URL/blob within a single
  render or export. Keep lightweight header/metadata checks off small dedicated
  decode/media threadpools so heavy work cannot starve them. Bound every `await`
  inside a shared or cross-unmount lock with a realistic network timeout so a
  stalled connection cannot wedge the lock indefinitely.
- **Static CI & security-scanner hygiene**: Before pushing, check commit-subject
  conventions, comment linters, cognitive complexity and boolean-expression
  limits, repeated string literals, background `create_task` reference tracking
  and `CancelledError` re-raising, and security-hotspot triggers (such as
  clear-text `http://` string literals where scheme parsing like
  `urlsplit(...).scheme` avoids the trigger).
- **DB index reality & write cost**: For partial or covering indexes, run `EXPLAIN (ANALYZE, BUFFERS)` under both `force_custom_plan` and `force_generic_plan` (PostgreSQL generic prepared plans cannot match partial-index predicates written with bound parameters instead of SQL literals). Before indexing frequently updated columns (including via `INCLUDE` or partial predicates), check write amplification and loss of PostgreSQL HOT updates against the measured read win.
- **Async event-loop & memory budget**: In async request handlers (especially
  lightweight endpoints like `/estimate` or `/preview`), never load full raw
  document blobs into memory or run synchronous CPU-heavy work (tokenizers,
  parsers) on the event loop when lightweight DB metadata (`words_total`,
  `size`, `status`) suffices.
- **Optional capability fallbacks**: If a helper depends on a model-specific
  resource (local tokenizer, pricing table, capability map), verify it falls
  back gracefully for models that lack it instead of raising.
- **At least one live localhost run**: Before sending to QA, run at least one
  real end-to-end request against localhost with a real DB and real config to
  compare predicted behavior (e.g. estimate range) against actual execution.

## 3. Enforce Shared Invariants Across Estimate / Reserve / Guard / Charge

Whenever a subsystem separates **estimate**, **reservation**, **runtime guard**,
and **final billing**:

- **Single definition of truth**: Reservation and runtime spend guards must
  measure the same quantity (e.g. billable vs raw provider spend). If they
  disagree, valid requests fail mid-flight or bypass caps.
- **Monotonicity of multi-term formulas**: Adding user input (e.g. a longer
  prompt alongside an attached file) must never *reduce* the estimated cost.
  Never subtract one term from another term's budget if they convert at
  different unit rates (e.g. heuristic chars/word vs real Cyrillic tokens/word).
- **Clean, validated persisted audit records**: Validate domain/JSONB models on
  construction and deserialization (reject negative, NaN/infinite, or malformed
  values). Keep internal transient tracking IDs (`call_id`, attempt handles)
  out of persisted JSONB/DB columns, and preserve the underlying failure reason
  when recording a fallback instead of overwriting it with a generic
  `'fallback'` label.

## 4. Model Async UI Hooks as an Explicit State Table (No Reactive Patching)

If you catch yourself patching a frontend hook twice for flicker or stale data,
stop and write down the full state transition table:

| Transition | Expected displayed value |
|---|---|
| Same identity scope (`modelId`, `mode`), params changed (file/prompt) | Retain last shown value (stale-while-revalidate) while fetching |
| Identity scope changed (e.g. model switch Haiku -> Opus, images toggle) | Clear immediately (`null`/loading) — never show another model's price |
| Warm cache hit on mount or key switch | Sync `lastShown` state/ref immediately so the next cache miss retains it |
| Non-abort fetch error | Clear stale fallback so an outdated value never lingers after failure |
| Account switch / logout / login | Scope any module-level LRU cache key by account/user ID (or clear on auth change) |

Also validate and clamp all shared input bounds (`maxItems`, `maxLength`,
`min..max`) in one shared helper so cache keys and API requests never diverge
or emit 422s on valid UI inputs.

Check these additional frontend runtime traps when touching storage, lazy
components, or sandboxed DOM:
- **Lazy/dynamic store registration**: When a reactive effect or store reaction
  tracks a dynamically imported component's store, guard the initial
  `undefined -> store` registration transition so late mounting never overwrites
  a persisted draft or restored state with empty defaults.
- **Restricted browser storage**: Wrap every Web Storage access—including
  enumeration (`storage.length`, `storage.key(i)`)—in `try/catch` so logout or
  cleanup routines never abort halfway in restricted/private contexts.
- **DOM event & sandbox boundaries**: When intercepting links or forms in
  sandboxed/user-content frames, preserve both `stopPropagation()` and
  `preventDefault()` / inline `return false` semantics, walk the full
  `composedPath()` across Shadow DOM boundaries, and capture native prototype
  getters/methods before untrusted code runs so guest scripts cannot spoof them.

## 5. Verify Standalone Validity & Cross-PR Sync When Splitting PRs

Before splitting a feature into separate PRs targeting `main` (not stacked):
- **Each PR must be self-contained on `main`**: Verify the PR works and delivers its invariant against clean `main` alone—never ship a partial index or migration whose matching query predicate lives only in another unmerged PR, and do not rely solely on stacked benchmarks to prove an individual PR works.
- **Cross-PR schema sync gates**: Check whether CI runs a schema sync gate (e.g. `check_openapi_sync`,
  GraphQL codegen check, protobuf drift check).
- If CI enforces backend<->frontend schema parity, either stack the frontend PR
  on the backend branch or hold the frontend schema update until the backend PR
  merges—otherwise the frontend PR will fail backend lint until merged.

## Pre-Handoff Checklist

Before opening a PR or pinging QA, confirm:
- [ ] All sibling entrypoints (`create` / `edit` / `add`), symmetric branches (`B2B`/`B2C`, `company`/`personal`, `unary`/`stream`), merged-account identities, and public/unauthenticated views enforce the same invariant; FK + row-lock reordering is verified under real DB concurrency (`FOR NO KEY UPDATE` vs `FOR UPDATE`), and auth headers validate parsed URL `origin` + path prefix.
- [ ] Upstream feature flags, outer wrappers, and all input variants were checked.
- [ ] All SQL-bound numeric/ID params validate DB column bounds (`int32`, `ge=1`), domain/model caps, UI↔API input limits, and persisted-model validation (returning `422`, not `500`).
- [ ] Mocked tests assert real query predicates (ownership/tenant filters) and non-default arguments, do not stub out real classifiers/limits or place assertions inside caught `except Exception:` callbacks, and verify `EXPLAIN`/migration DDL against real emitted SQL.
- [ ] Aggregate per-request byte/count budgets reserve in-flight bytes without TOCTOU races (charging rejected downloads too), repeated resource parsing is deduplicated per render, lightweight checks avoid small media threadpools, and shared/cross-unmount locks bound every `await` with realistic timeouts.
- [ ] New partial/covering indexes are actually matched by queries in the same PR (or already on `main`) and their write/HOT-update cost is justified.
- [ ] Lightweight async endpoints avoid loading large blobs or running sync CPU work on the event loop.
- [ ] Multi-term formulas are monotonic and guards match reservations in units.
- [ ] Frontend async hooks and DOM guards handle warm-cache hits, scope switches, lazy store registration (`prev === undefined`), restricted storage, `stopPropagation()` vs `return false`, Shadow DOM `composedPath()`, and account-scoped caching.
- [ ] Static CI gates (commit subjects, comment linters, complexity/hotspot/task-tracking rules) and cross-PR schema sync gates pass cleanly on standalone `main`.
- [ ] At least one real (non-mocked) end-to-end request ran locally before QA handoff.
