---
name: idiomatic-rust-backend
description: >-
  Strip accidental complexity and boilerplate from Rust backend services and SQL
  repositories: redundant Arc around Arc-backed handles, nested TryFrom SQL row
  chains, StrDeserializer enum parsing, fallible constant casts, and 1:1 proxy
  functions.
---

# Idiomatic Rust Backend & Persistence

Remove accidental indirection and boilerplate from Rust services and database
repositories without altering SQL semantics, wire contracts, or error handling.

## Patterns to Simplify

### 1. Double `Arc` Around Internally `Arc`-Backed Handles

Handles such as `sqlx::PgPool`, `sea_orm::DatabaseConnection`,
`redis::aio::ConnectionManager`, and `reqwest::Client` are already `Arc`-backed
and cheap to clone. Storing `Arc<DatabaseConnection>` adds double indirection
and `.as_ref()` noise.

- Store the handle by value in services and repositories.
- If an existing DI container still passes `Arc<Handle>`, unwrap once at the
  boundary (`handle.as_ref().clone()`) instead of churning unrelated services.

```rust
// Bad
struct OrderRepo { db: Arc<DatabaseConnection> }

// Good
struct OrderRepo { db: DatabaseConnection }
```

### 2. Nested `TryFrom` Row Chains & Redundant `LEFT JOIN` `None`-Checks

Avoid "matryoshka" `TryFrom<PageRow>` -> `Row` -> `Domain` conversions and
exhaustive `None` checks across every nullable column when SQL guarantees a
missing `LEFT JOIN` has `id IS NULL`.

- Use an inherent `into_<domain>(self) -> Result<Option<Domain>, Error>` method.
- Gate on the joined primary key (`let Some(id) = self.id else { return Ok(None); };`),
  then unwrap only the `NOT NULL` columns needed, logging and returning a
  persistence error if a row is unexpectedly partial.

```rust
impl PageRow {
  fn into_order(self) -> Result<Option<Order>, OrderError> {
    let Some(id) = self.id else { return Ok(None); };
    let (Some(status), Some(created_at)) = (self.status, self.created_at) else {
      tracing::error!(id, "incomplete row returned from join query");
      return Err(OrderError::Persistence);
    };
    Ok(Some(Order { id, status: parse_status(&status)?, created_at }))
  }
}
```

### 3. `StrDeserializer` Abuse for Stored Text Enums

Constructing `serde::de::value::StrDeserializer` to parse a SQL text column
drags serde internals into persistence and obscures the stored values.

- Implement `std::str::FromStr` with a small unit error type (or your ORM's
  column decoder) and map failures to the domain persistence error with
  structured logging.
- Keep a unit test asserting `FromStr` matches `serde` wire values so they
  cannot drift.

```rust
// Bad
let de = serde::de::value::StrDeserializer::<serde::de::value::Error>::new(raw);
Status::deserialize(de).map_err(|_| OrderError::Persistence)

// Good
impl FromStr for Status {
  type Err = UnknownStatus;
  fn from_str(s: &str) -> Result<Self, Self::Err> {
    match s {
      "open" => Ok(Self::Open),
      "closed" => Ok(Self::Closed),
      _ => Err(UnknownStatus),
    }
  }
}
```

### 4. Fallible Runtime Conversions of Small Constants

Declaring `const PAGE_SIZE: usize = 30;` forces `i64::try_from(PAGE_SIZE + 1)`
or `as` casts (banned under `clippy::pedantic`).

- Declare small bounded constants as `u8` or `u16` so both `i64::from(PAGE_SIZE)`
  and `usize::from(PAGE_SIZE)` are infallible and cast-free.

```rust
// Bad
const PAGE_SIZE: usize = 30;
let limit = i64::try_from(PAGE_SIZE + 1).unwrap_or(i64::MAX);

// Good
const PAGE_SIZE: u8 = 30;
let limit = i64::from(PAGE_SIZE) + 1;
let page_size = usize::from(PAGE_SIZE);
```

### 5. 1:1 Repository Proxy Free Functions

A `pub(crate) async fn list_orders(db: &DatabaseConnection, ...)` called by
exactly one method on `PgOrderRepository` doubles signatures and jump-to-def
hops with zero reuse.

- Inline the body directly into the repository method.
- Keep a free function only when genuinely shared across multiple callers or
  transactions via a generic connection/executor trait.

## Invariants to Preserve

- Keep SQL query shapes (CTEs, `LEFT JOIN`s, `NOT NULL` / ownership checks),
  public `serde`/OpenAPI wire contracts, and structured `tracing::error!` logs
  intact.
- Never introduce `#[allow(...)]` suppressions or `as` casts; verify with
  `cargo clippy --all-targets` (`-W clippy::pedantic -D warnings`) and unit
  tests covering `FromStr`/serde parity plus empty, partial, and invalid rows.
