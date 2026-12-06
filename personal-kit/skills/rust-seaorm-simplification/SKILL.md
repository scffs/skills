---
name: rust-seaorm-simplification
description: >-
  Use this skill when reviewing, auditing, or refactoring Rust backend services
  and SeaORM repositories to remove boilerplate and over-engineering—such as
  redundant Arc wrappers around internally Arc-backed handles, nested TryFrom
  SQL row conversions, StrDeserializer enum parsing, runtime constant cast
  helpers, and 1:1 repository proxy functions.
---

# Rust & SeaORM Simplification

A targeted checklist for stripping accidental complexity from Rust services and
SeaORM repositories without changing runtime semantics, SQL contracts, or public
API behavior.

## When to Trigger

Apply this skill when:
- Reviewing a new or modified Rust/SeaORM repository or service module for
  boilerplate and over-engineering.
- Auditing `FromQueryResult` row mappers, enum parsing from SQL columns, or
  connection handle plumbing (`Arc<DatabaseConnection>`, `Arc<ConnectionManager>`).
- Refactoring a repository after feature delivery to tighten types and reduce
  indirection while keeping `clippy::pedantic` clean.

## What to Keep / Do Not Break

Before simplifying, identify and preserve these invariants:
- **SQL semantics and snapshot consistency**: Keep single-query CTEs, `LEFT JOIN`
  shapes, and `NOT NULL` / ownership checks intact.
- **Public wire and API contracts**: Preserve `serde` representations (e.g.,
  `#[serde(rename_all = "camelCase")]`), OpenAPI schemas, and domain error
  variants.
- **Error observability**: Keep structured `tracing::error!` logs and mapping to
  domain persistence errors (e.g., `Error::Persistence`) when database rows or
  stored enum strings are invalid.
- **Shared transaction helpers**: Keep free functions that accept
  `&impl ConnectionTrait` when they are genuinely shared across transactions or
  multiple repositories.
- **Broad DI boundaries**: Do not churn an entire DI container or unrelated
  services in the same PR just to unwrap a shared `Arc<DatabaseConnection>`;
  clone the inner handle (`db.as_ref().clone()`) at the DI boundary instead.

## Simplification Checklist

### 1. Redundant `Arc` Around Internally `Arc`-Backed Handles

SeaORM's `DatabaseConnection` and Redis's `ConnectionManager` are already cheap
to clone (`Arc`-backed internally). Wrapping them in `Arc<...>` inside
repositories and services adds double indirection and `.as_ref()` noise.

**Rule**: Store `DatabaseConnection` (or `ConnectionManager`) by value in
services and repositories. If the DI container still passes
`Arc<DatabaseConnection>` to other services, unwrap once at the call site with
`db.as_ref().clone()` rather than rewriting unrelated services.

**Before:**
```rust
pub struct NotificationsService {
  repository: PgNotificationsRepository,
}

impl NotificationsService {
  pub const fn new(database: Arc<DatabaseConnection>) -> Self {
    Self { repository: PgNotificationsRepository::new(database) }
  }
}

pub(crate) struct PgNotificationsRepository {
  database: Arc<DatabaseConnection>,
}
```

**After:**
```rust
pub struct NotificationsService {
  repository: PgNotificationsRepository,
}

impl NotificationsService {
  pub const fn new(database: DatabaseConnection) -> Self {
    Self { repository: PgNotificationsRepository::new(database) }
  }
}

pub(crate) struct PgNotificationsRepository {
  database: DatabaseConnection,
}

// At a shared DI boundary that still holds Arc<DatabaseConnection>:
// NotificationsService::new(main_database.as_ref().clone())
```

---

### 2. Nested `TryFrom` Row Chains & Redundant `None`-Checks

When a query returns a `LEFT JOIN` page row (where the joined entity may be
absent), avoid constructing an intermediate `Row` struct inside
`TryFrom<PageRow> for Option<Domain>` ("matryoshka" conversions) and avoid
checking every nullable column for `None` when SQL guarantees that a missing
join has `id IS NULL`.

**Rule**: Replace `TryFrom<Row>` / `TryFrom<PageRow>` chains with direct
`into_<domain>(self)` inherent methods. For `LEFT JOIN` rows, gate on the
primary key (`let Some(id) = self.id else { return Ok(None); };`), then unwrap
only the `NOT NULL` columns needed to construct the domain struct directly,
logging and returning a persistence error if a row is unexpectedly partial.

**Before:**
```rust
impl TryFrom<NotificationPageRow> for Option<Notification> {
  type Error = NotificationError;

  fn try_from(row: NotificationPageRow) -> Result<Self, Self::Error> {
    match (row.id, row.kind, row.created_at_unix) {
      (Some(id), Some(kind), Some(created_at_unix)) => {
        Ok(Some(Notification::try_from(NotificationRow {
          id,
          kind,
          actor_display_name: row.actor_display_name,
          target_path: row.target_path,
          created_at_unix,
          read_at_unix: row.read_at_unix,
        })?))
      }
      (None, None, None)
        if row.actor_display_name.is_none()
          && row.target_path.is_none()
          && row.read_at_unix.is_none() =>
      {
        Ok(None)
      }
      _ => Err(NotificationError::Persistence),
    }
  }
}
```

**After:**
```rust
impl NotificationPageRow {
  fn into_notification(self) -> Result<Option<Notification>, NotificationError> {
    let Some(id) = self.id else {
      return Ok(None);
    };

    let (Some(kind), Some(created_at_unix)) = (self.kind, self.created_at_unix) else {
      tracing::error!(id, "Incomplete notification row returned from page query");
      return Err(NotificationError::Persistence);
    };

    Ok(Some(Notification {
      id,
      kind: parse_stored_kind(&kind)?,
      actor_display_name: self.actor_display_name,
      target_path: self.target_path,
      created_at_unix,
      read_at_unix: self.read_at_unix,
    }))
  }
}
```

---

### 3. Heavyweight Deserialization of Stored Enums

Constructing `serde::de::value::StrDeserializer` to parse a text column from SQL
drags serde machinery into the persistence layer and hides the exact stored
variants.

**Rule**: Implement `std::str::FromStr` with a small unit error type (or
`sea_orm::TryGetable` when decoding directly in SeaORM queries), and keep a
thin helper that logs invalid stored values and maps the error to the domain's
persistence error. Add a unit test asserting `FromStr` matches `serde` wire
values so they cannot drift.

**Before:**
```rust
use serde::Deserialize as _;

fn parse_stored_kind(value: &str) -> Result<NotificationKind, NotificationError> {
  let deserializer = serde::de::value::StrDeserializer::<serde::de::value::Error>::new(value);

  NotificationKind::deserialize(deserializer).map_err(|error| {
    tracing::error!(%error, "Invalid notification kind in storage");
    NotificationError::Persistence
  })
}
```

**After:**
```rust
#[derive(Debug, Clone, PartialEq, Eq, thiserror::Error)]
#[error("unknown notification kind")]
pub struct UnknownNotificationKind;

impl FromStr for NotificationKind {
  type Err = UnknownNotificationKind;

  fn from_str(value: &str) -> Result<Self, Self::Err> {
    match value {
      "welcome" => Ok(Self::Welcome),
      "friendAccepted" => Ok(Self::FriendAccepted),
      _ => Err(UnknownNotificationKind),
    }
  }
}

fn parse_stored_kind(value: &str) -> Result<NotificationKind, NotificationError> {
  value.parse().map_err(|error| {
    tracing::error!(%error, "Invalid notification kind in storage");
    NotificationError::Persistence
  })
}
```

---

### 4. Constant Conversion Helpers & 1:1 Repository Proxy Wrappers

Two small boilerplate patterns often appear together in repository files:
1. **Runtime fallible conversions of small constants**: Declaring
   `const PAGE_SIZE: usize = 30;` forces `i64::try_from(PAGE_SIZE + 1).unwrap_or(i64::MAX)`
   under `clippy::pedantic` (which forbids `as` casts). Use a small unsigned
   type (`u8` or `u16`) instead so both `i64::from(PAGE_SIZE)` and
   `usize::from(PAGE_SIZE)` are infallible and cast-free.
2. **1:1 proxy free functions**: A `pub(crate) async fn` taking
   `&DatabaseConnection` that is called by exactly one method on
   `Pg*Repository` doubles doc comments, signatures, and jump-to-definition
   hops. Inline the body directly into the repository method. Keep a free
   function only when it is reused across callers or transactions via
   `&impl ConnectionTrait`.

**Before:**
```rust
const PAGE_SIZE: usize = 30;

fn page_fetch_limit() -> i64 {
  i64::try_from(PAGE_SIZE + 1).unwrap_or(i64::MAX)
}

pub(crate) async fn list_notifications(
  database: &DatabaseConnection,
  owner_id: i64,
  before_id: Option<i64>,
) -> Result<NotificationPage, NotificationError> {
  // ... uses page_fetch_limit().into() and PAGE_SIZE
}

impl PgNotificationsRepository {
  pub async fn list(
    &self,
    owner_id: i64,
    before_id: Option<i64>,
  ) -> Result<NotificationPage, NotificationError> {
    list_notifications(self.database.as_ref(), owner_id, before_id).await
  }
}
```

**After:**
```rust
const PAGE_SIZE: u8 = 30;

impl PgNotificationsRepository {
  pub async fn list(
    &self,
    owner_id: i64,
    before_id: Option<i64>,
  ) -> Result<NotificationPage, NotificationError> {
    // One row beyond a page reveals whether another page exists.
    let fetch_limit = i64::from(PAGE_SIZE) + 1;
    // ... query using fetch_limit.into()
    let page_size = usize::from(PAGE_SIZE);
    let has_more = items.len() > page_size;
    items.truncate(page_size);
    // ...
  }
}
```

## Verification Rules

After applying any of these simplifications:
1. **Enum parity test**: Verify unit tests cover both `serde` and `FromStr`
   round-trips for every enum variant and an unknown value.
2. **Row mapper tests**: Verify unit tests cover valid rows, empty `LEFT JOIN`
   rows (`id: None`), partially populated rows (`id: Some(...)` with missing
   `NOT NULL` column), and invalid enum strings.
3. **Lints without suppressions**: Run `cargo clippy --all-targets` (including
   workspace `clippy::pedantic` settings) and confirm zero new warnings and zero
   `#[allow(...)]` or `as` casts introduced.
4. **Tests**: Run unit and integration tests for the touched crate(s) (and the
   repository's full quality-gate command before concluding).
5. **Diff hygiene**: Confirm no unrelated DI wiring or SQL query semantics were
   altered.
