---
name: seaorm-2
description: >-
  Use this skill to build and maintain Rust database applications with SeaORM 2: choosing database and Tokio features, writing the 2.0 dense entity format with `#[sea_orm::model]`, defining relations, using strongly typed `COLUMN`, CRUD and ActiveModel, nested ActiveModel saves, entity loader and nested selects, transactions, error handling, migrations, the entity-first schema-sync workflow, SQLite and mock testing, and SeaORM 2 changes from 1.0. Trigger it when the user mentions SeaORM, sea-orm, sea-orm-cli, SeaORM entities, ActiveModel, migrations with SeaORM, SeaORM relations, entity-first, or upgrading to SeaORM 2. Chinese cues — SeaORM 2, SeaORM 实体, ActiveModel, 数据库迁移, 关系映射, 实体优先, Rust ORM, 嵌套保存, 事务. Skip raw SQL-only work, non-Rust ORMs, and database administration unrelated to application code.
---

# SeaORM 2

SeaORM is an async, dynamic ORM for Rust. SeaORM 2 is a major release: it keeps the async core while adding a dense entity format, strongly typed columns, nested ActiveModel saves, the Entity Loader, and an entity-first schema workflow.

## Version and prerequisites

- SeaORM 2.x; the current docs and repository at the time of writing are `2.0.4`.
- Rust **1.94+** for `sea-orm` 2.0.4; check `rust-version` for the exact version you pin.
- `sea-orm-cli` 2.x for migrations and entity generation: `cargo install sea-orm-cli@^2.0`.
- A database: PostgreSQL, MySQL/MariaDB, or SQLite. SQL Server is a separate SeaORM-X backend.
- Tokio is the supported async runtime in the docs; `async-std` is deprecated. SeaORM 2 also offers `sea-orm-sync` with Rusqlite for synchronous use, but use the async API unless the project is explicitly synchronous.

## Core rules

1. **Pin the version and choose the database/runtime features explicitly.** Do not rely on defaults for the driver.
2. **Use the 2.0 dense entity format** with `#[sea_orm::model]` plus `#[derive(DeriveEntityModel)]` for new code. It generates `COLUMN`, `ModelEx`, `ActiveModelEx`, and the Entity Loader. `compact_model` is the 1.0-style format and does not support the new nested features.
3. **Use `COLUMN` for type-checked queries.** `user::COLUMN.name.contains("Bob")` is checked at compile time; the old `Column` enum accepts mismatched value types.
4. **Treat `ActiveModel` as tri-state.** `Set` writes, `Unchanged` skips, `NotSet` omits. `save` is the default for insert-or-update; use `insert`/`update` when the intent is explicit.
5. **Use `save` on nested ActiveModels for aggregate writes.** SeaORM walks the tree, orders inserts/updates by foreign keys, and wraps the operation in a transaction.
6. **Avoid N+1 queries.** Use `Entity::load().with(...)`, `find_with_related`, `find_also_related`, or `LoaderTrait` instead of per-row queries.
7. **Use transactions for multi-step writes.** Prefer the closure API; use `begin`/`commit` when lifetimes make the closure impossible.
8. **Handle `DbErr`.** Use `sql_err()` for unique/foreign-key violations; do not `unwrap()` in request paths.
9. **Choose migrations or entity-first, not both blindly.** Migrations are explicit and production-safe; `schema-sync` is idempotent but non-destructive and should not run in production without a deliberate policy.
10. **Test with SQLite and the mock interface for logic; test the real database for database-specific behavior.**
11. **Respect database differences.** Unsigned integers, native enums, arrays, `RETURNING`, and isolation levels differ across PostgreSQL, MySQL, and SQLite.

## Install

```toml
[dependencies]
sea-orm = { version = "2.0", features = [
    "sqlx-postgres",          # or sqlx-mysql / sqlx-sqlite
    "runtime-tokio-rustls",   # or runtime-tokio-native-tls
    "macros",
] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

- `macros` is in the default features, but list it explicitly when you disable defaults.
- SQLite only needs `runtime-tokio`; there is no TLS feature to choose.
- Add `with-json`, `with-chrono`/`with-time`, `with-uuid`, `with-rust_decimal`, `with-bigdecimal`, `with-ipnetwork`, `postgres-array`, `postgres-vector`, or `with-arrow` only when the model uses them.
- Add `mock` for `MockDatabase`, `schema-sync`/`entity-registry` for entity-first, and `rbac`/`seaography` only for those features.

## Quick start

```rust
use sea_orm::{Database, DatabaseConnection, DbErr, EntityTrait};

#[tokio::main]
async fn main() -> Result<(), DbErr> {
    let db: DatabaseConnection =
        Database::connect("postgres://user:pass@localhost/app").await?;

    let users = user::Entity::find().all(&db).await?;
    println!("{} users", users.len());

    db.close().await?;
    Ok(())
}
```

Entity:

```rust
use sea_orm::entity::prelude::*;

#[sea_orm::model]
#[derive(Clone, Debug, PartialEq, Eq, DeriveEntityModel)]
#[sea_orm(table_name = "user")]
pub struct Model {
    #[sea_orm(primary_key)]
    pub id: i32,
    #[sea_orm(unique)]
    pub email: String,
    pub name: String,
    #[sea_orm(has_one)]
    pub profile: HasOne<super::profile::Entity>,
    #[sea_orm(has_many)]
    pub posts: HasMany<super::post::Entity>,
}

impl ActiveModelBehavior for ActiveModel {}
```

Do not delete the `ActiveModelBehavior` impl block, even when it is empty.

## Entity format essentials

```rust
#[sea_orm::model]
#[derive(Clone, Debug, PartialEq, Eq, DeriveEntityModel)]
#[sea_orm(table_name = "post")]
pub struct Model {
    #[sea_orm(primary_key)]
    pub id: i32,
    pub user_id: i32,
    #[sea_orm(column_type = "Text")]
    pub body: String,
    #[sea_orm(column_name = "created_at")]
    pub created: DateTimeUtc,
    #[sea_orm(belongs_to, from = "user_id", to = "id")]
    pub author: BelongsTo<super::user::Entity>,
}

impl ActiveModelBehavior for ActiveModel {}
```

- `table_name`, `schema_name`, `rename_all`, `column_name`, `column_type`, `default_value`, `default_expr`, `unique`, `indexed`, `nullable`, `select_as`, `save_as`, `ignore`, `renamed_from`, and `unique_key` are the main attributes.
- Composite primary keys: annotate multiple fields with `primary_key`; max arity is 12.
- `auto_increment` defaults to true for a primary key; set `auto_increment = false` for assigned/composite keys.
- Prefer signed integers for PostgreSQL compatibility; PostgreSQL has no native unsigned types.
- Use `#[sea_orm(ignore)]` only for fields that must not map to a column.

## Relations

```rust
// One-to-one: user has one profile; profile belongs to user.
#[sea_orm(has_one)]
pub profile: HasOne<super::profile::Entity>,

// One-to-many: user has many posts.
#[sea_orm(has_many)]
pub posts: HasMany<super::post::Entity>,

// Inverse side: always define belongs_to on the side with the foreign key.
#[sea_orm(belongs_to, from = "user_id", to = "id")]
pub author: BelongsTo<super::user::Entity>,
```

- One-to-one inverse requires a unique foreign key.
- One-to-many uses a non-unique foreign key.
- Many-to-many uses `has_many, via = "junction_table"` on both sides and `belongs_to` on the junction entity.
- Nullable relations use `BelongsTo<Option<Entity>>` and an optional foreign-key field.
- For multi-hop relations, define a `Linked` implementation and use `join_linked`/`left_join_linked` or nested partial models.
- Use `#[sea_orm::model]` for relation fields; `compact_model` does not generate the nested machinery.

## CRUD and ActiveModel

```rust
use sea_orm::{ActiveModelTrait, EntityTrait, Set};

// Insert
let user = user::ActiveModel {
    name: Set("Bob".into()),
    email: Set("bob@example.com".into()),
    ..Default::default()
}
.insert(db)
.await?;

// Find by unique key generated from #[sea_orm(unique)]
let user = user::Entity::find_by_email("bob@example.com").one(db).await?;

// Update only the fields that changed
let mut user: user::ActiveModel = user.unwrap().into();
user.name = Set("Robert".into());
let user = user.update(db).await?;

// Delete
user::Entity::delete_by_id(user.id).exec(db).await?;
```

- `insert` returns the fresh `Model` with generated fields.
- `Entity::insert(...).exec(db)` returns `InsertResult`; `insert_many` returns `InsertManyResult` with `last_insert_id: Option<_>`.
- In 2.0, an empty `insert_many` set inserts nothing and returns `None` instead of erroring.
- `save` inserts when the primary key is not set and updates when it is; it is the default choice for upserts.
- `ActiveModelTrait::is_changed` tells whether any field is `Set`.
- `Update::one(...)` and `Delete::one(...)` require `.validate()?` before `.build()` to catch an unset primary key.
- `exec_with_returning` is typed for `insert`/`insert_many`; `exec_with_returning_many` is deprecated.

## Queries

```rust
use sea_orm::{ColumnTrait, EntityTrait, QueryFilter, QueryOrder};

let users = user::Entity::find()
    .filter(user::COLUMN.name.contains("bob"))
    .filter(user::COLUMN.id.between(1, 100))
    .order_by_asc(user::COLUMN.id)
    .all(db)
    .await?;
```

- `COLUMN` is generated per entity; it is type-aware and rejects mismatched values at compile time.
- `Entity::find_by_id` and composite-key `find_by_id((a, b))` are the primary-key shortcuts.
- Unique columns generate `find_by_<field>` and `filter_by_<field>`; `unique_key = "name"` generates `find_by_<name>((a, b))`.
- Use `Condition::all()`/`Condition::any()` for nested boolean filters, and `.apply_if(option, ...)` for optional filters.
- Use `has_related(Entity, condition)` for `EXISTS` filters across any relation.
- Pagination: `.paginate(db, page_size)` and `fetch_and_next()`.
- Cursor pagination: `.cursor_by(Column::Id).after(x).before(y).first(n)`.
- Eager load: `find_also_related` for 1-1, `find_with_related` for 1-N/M-N.
- Batch load: `LoaderTrait::load_one`/`load_many`.
- Entity Loader: `Entity::load().with(RelatedEntity).one(db)` returns `ModelEx`, without N+1.
- Custom selects: `select_only`, `column`, `column_as`, `into_tuple`, `FromQueryResult`, or `DerivePartialModel`.
- JSON output: `.into_json()`; raw SQL: `.from_raw_sql(raw_sql!(Backend, "... {id} ... {..ids}"))`.
- Streaming: `.stream(db).await?` holds a connection until the stream is dropped.

## Nested ActiveModel

```rust
let user = user::ActiveModel::builder()
    .set_name("Bob")
    .set_email("bob@example.com")
    .set_profile(profile::ActiveModel::builder().set_picture("bob.jpg"))
    .add_post(post::ActiveModel::builder().set_title("Hello"))
    .save(db)
    .await?;
```

- Requires the `#[sea_orm::model]` dense format.
- `set_*` sets a one-to-one/belongs-to child; `add_*` appends a one-to-many/many-to-many child.
- `save` detects changes, orders operations by foreign keys, and runs them in a transaction.
- For a one-to-many collection, `append` is non-destructive; `replace_all` makes the vector the exact set and deletes missing children.
- `cascade_delete` removes dependents in the correct order; weak nullable `belongs_to` sets the foreign key to null instead of deleting.
- Saving an unchanged ActiveModel again is a no-op.

## Transactions

```rust
use sea_orm::TransactionTrait;

db.transaction::<_, (), DbErr>(|txn| {
    Box::pin(async move {
        user::ActiveModel { /* ... */ }.save(txn).await?;
        post::ActiveModel { /* ... */ }.save(txn).await?;
        Ok(())
    })
})
.await?;
```

- The closure commits on `Ok` and rolls back on `Err`.
- Use `db.begin().await?` and `txn.commit().await?` when the closure lifetime is impossible.
- Nested transactions use `SAVEPOINT`.
- `transaction_with_config`/`begin_with_config` set isolation and access mode on MySQL/PostgreSQL.
- Pass `txn` (a `&DatabaseTransaction`) to queries instead of the pool `db` when the operation must be atomic.

## Errors

```rust
use sea_orm::{DbErr, SqlErr};

match result {
    Err(err) => match err.sql_err() {
        Some(SqlErr::UniqueConstraintViolation(_)) => { /* conflict */ }
        Some(SqlErr::ForeignKeyConstraintViolation(_)) => { /* invalid reference */ }
        _ => return Err(err),
    },
    Ok(value) => value,
}
```

- All runtime errors are `DbErr`.
- 2.0 adds `DbErr::PrimaryKeyNotSet`, `DbErr::BackendNotSupported`, and `DbErr::AccessDenied`.
- Use `RuntimeErr::SqlxError` and `sqlx::Error::Database` for driver-specific error codes.
- Do not expose raw database errors to API clients; map them to domain errors.

## Migrations and entity-first

Schema-first with migrations:

```bash
cargo install sea-orm-cli@^2.0
sea-orm-cli migrate init
sea-orm-cli migrate generate create_user
sea-orm-cli migrate up
sea-orm-cli migrate status
```

```rust
use migration::{Migrator, MigratorTrait};

Migrator::up(&db, None).await?;
```

Entity-first with `schema-sync`:

```toml
sea-orm = { version = "2.0", features = ["schema-sync", "entity-registry", ...] }
```

```rust
let db = Database::connect(url).await?;
db.get_schema_registry("my_crate::entity::*").sync(&db).await?;
```

- `sync` creates missing tables, columns, keys, and indexes idempotently.
- It does not drop tables, columns, or foreign keys; dropping an index is the exception.
- It runs schema discovery on every call; do not run it unconditionally in production.
- `apply` is for initial setup inside migrations; `sync` is for convergence.
- `SchemaBuilder` can register entities explicitly or by module path.
- See [`references/migrations-and-schema.md`](references/migrations-and-schema.md).

## Testing

```rust
#[tokio::test]
async fn users_can_be_created() -> Result<(), DbErr> {
    let db = Database::connect("sqlite::memory:").await?;
    db.get_schema_builder()
        .register(user::Entity)
        .register(profile::Entity)
        .apply(&db)
        .await?;

    // exercise the repository/service with &db
    Ok(())
}
```

- SQLite in-memory is fast for domain logic; enable `sqlx-sqlite` and `runtime-tokio`.
- `SchemaBuilder` requires `schema-sync` (and `entity-registry` if using module paths).
- Use `MockDatabase` with the `mock` feature for unit tests of query logic:
  `MockDatabase::new(DatabaseBackend::Postgres).append_query_results(...).append_exec_results(...).into_connection()`.
- Validate the transaction log with `db.into_transaction_log()`.
- Use Testcontainers or a real database for PostgreSQL/MySQL-specific behavior, migrations, and native types.

## SeaORM 2 changes to watch

- `DatabaseConnection` is a struct wrapping an inner enum, not an enum.
- Dense entities use `#[sea_orm::model]`; `compact_model` is the 1.0 format.
- `COLUMN` constants and unique-key `find_by_*` methods are new.
- Entity Loader, `ModelEx`, `ActiveModelEx`, and nested `save` are new.
- `insert_many` returns `InsertManyResult` with an optional last insert id; empty input is allowed.
- `Update::one`/`Delete::one` require `.validate()?`.
- New `DbErr` variants replace several panics.
- `raw_sql!` supports `{id}` bindings and `{..ids}` array expansion.
- `has_related` generates `EXISTS` filters across relation types.
- The empty `Relation` enum is no longer required for entities without relations.
- MSRV is 1.94 for 2.0.4; verify before upgrading.

## Feature flags

| Area | Features |
| --- | --- |
| Drivers | `sqlx-postgres`, `sqlx-mysql`, `sqlx-sqlite`; `rusqlite` via `sea-orm-sync` |
| Runtime | `runtime-tokio`, `runtime-tokio-rustls`, `runtime-tokio-native-tls` |
| Core | `macros` (default), `stream` (default), `debug-print` |
| Types | `with-json`, `with-chrono`, `with-time`, `with-uuid`, `with-rust_decimal`, `with-bigdecimal`, `with-ipnetwork`, `with-jiff` |
| Database-specific | `postgres-array`, `postgres-vector`, `with-arrow`, `mariadb-use-returning`, `sqlite-use-returning-for-3_35` |
| Workflow | `schema-sync`, `entity-registry`, `mock`, `rbac`, `seaography` |

## Anti-patterns

- **Using `Column` where `COLUMN` would type-check.** Prefer `COLUMN` in new code.
- **Calling `unwrap()` on database results in request paths.** Map `DbErr`.
- **Per-row relation queries.** Use `Entity::load`, `find_with_related`, or `load_many`.
- **Manually inserting a parent and children in separate transactions.** Use nested `save` or an explicit transaction.
- **Running `schema-sync` in production unconditionally.** Gate it by environment.
- **Assuming `u64` works on SQLite.** It does not; use `i64` or a string/bytes representation.
- **Assuming native enums/arrays/returning work everywhere.** Check the backend.
- **Editing generated entities without the preserve option.** Use `--experimental-preserve-user-modifications` or keep custom code outside generated files.
- **Using `compact_model` and expecting `ModelEx`/nested save.** Use `#[sea_orm::model]`.

## Validation checklist

- [ ] The pinned `sea-orm` version is 2.x and Rust meets its MSRV.
- [ ] Exactly one database driver and one runtime/TLS combination are enabled.
- [ ] New entities use `#[sea_orm::model]` + `DeriveEntityModel`.
- [ ] Every foreign-key field has a `belongs_to` relation on the owning side.
- [ ] Queries use `COLUMN` or typed columns; no stringly typed column names.
- [ ] Multi-step writes use a transaction or nested `save`.
- [ ] Relation reads avoid N+1 with the Entity Loader or batch loaders.
- [ ] `DbErr` is mapped, not unwrapped.
- [ ] Migrations or `schema-sync` are intentional and environment-gated.
- [ ] SQLite/mock tests cover logic; real-database tests cover backend-specific behavior.
- [ ] Database-specific types and features are enabled explicitly.

## Reference map

| Task | Read |
| --- | --- |
| Dense entities, attributes, relations, nested ActiveModel, Entity Loader | [`references/entities-and-relations.md`](references/entities-and-relations.md) |
| Connection, CRUD, filters, pagination, joins, partial models, JSON, raw SQL | [`references/crud-and-queries.md`](references/crud-and-queries.md) |
| Transactions, errors, SQLite and mock testing | [`references/transactions-errors-testing.md`](references/transactions-errors-testing.md) |
| Migrations, `sea-orm-cli`, entity-first schema sync, schema statements | [`references/migrations-and-schema.md`](references/migrations-and-schema.md) |
| Features, types, SeaORM 2 changes, upgrade checklist | [`references/features-and-seaorm2.md`](references/features-and-seaorm2.md) |

## Official links

- SeaORM docs: <https://www.sea-ql.org/SeaORM/docs/index/>
- SeaORM 2.0 what's new: <https://www.sea-ql.org/SeaORM/docs/introduction/whats-new/>
- SeaORM 2.0 walkthrough: <https://www.sea-ql.org/blog/2025-12-05-sea-orm-2.0/>
- SeaORM 2.0 migration guide: <https://www.sea-ql.org/blog/2026-01-12-sea-orm-2.0/>
- SeaORM repository: <https://github.com/SeaQL/sea-orm>
- SeaORM API docs: <https://docs.rs/sea-orm/2.0.0/sea_orm/>
- SeaORM migration API: <https://docs.rs/sea-orm-migration/latest/sea_orm_migration/>
