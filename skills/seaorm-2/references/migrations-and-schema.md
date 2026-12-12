# Migrations and schema management

SeaORM supports two workflows: schema-first with migrations and generated entities, and entity-first with `schema-sync`. Choose one deliberately.

## Contents

- [Install the CLI](#install-the-cli)
- [Set up migrations](#set-up-migrations)
- [Write a migration](#write-a-migration)
- [Run migrations](#run-migrations)
- [Generate entities](#generate-entities)
- [Entity-first schema sync](#entity-first-schema-sync)
- [Schema statements](#schema-statements)
- [Seeding](#seeding)
- [Production rules](#production-rules)

## Install the CLI

```bash
cargo install sea-orm-cli@^2.0
sea-orm-cli -h
sea-orm-cli generate entity -h
```

Set `DATABASE_URL` in the environment or a `.env` file:

```env
DATABASE_URL=postgres://user:pass@localhost/app
```

## Set up migrations

```bash
sea-orm-cli migrate init
```

This creates:

```text
migration/
├── Cargo.toml
├── README.md
└── src/
    ├── lib.rs
    ├── main.rs
    └── mYYYYMMDD_HHMMSS_create_table.rs
```

Use a Cargo workspace with separate app, entity, and migration crates. The migration crate depends on `sea-orm-migration = "2.0"`.

## Write a migration

```rust
use sea_orm_migration::prelude::*;

#[derive(DeriveMigrationName)]
pub struct Migration;

#[async_trait::async_trait]
impl MigrationTrait for Migration {
    async fn up(&self, manager: &SchemaManager) -> Result<(), DbErr> {
        manager
            .create_table(
                Table::create()
                    .table(User::Table)
                    .if_not_exists()
                    .col(pk_auto(User::Id))
                    .col(string(User::Email))
                    .col(string(User::Name))
                    .to_owned(),
            )
            .await?;

        manager
            .create_index(
                Index::create()
                    .name("idx-user-email")
                    .table(User::Table)
                    .col(User::Email)
                    .unique()
                    .take(),
            )
            .await
    }

    async fn down(&self, manager: &SchemaManager) -> Result<(), DbErr> {
        manager
            .drop_table(Table::drop().table(User::Table).to_owned())
            .await
    }
}

#[derive(DeriveIden)]
enum User {
    Table,
    Id,
    Email,
    Name,
}
```

Add the migration to the migrator in chronological order:

```rust
pub use sea_orm_migration::*;

mod m20260101_000001_create_user;

pub struct Migrator;

#[async_trait::async_trait]
impl MigratorTrait for Migrator {
    fn migrations() -> Vec<Box<dyn MigrationTrait>> {
        vec![Box::new(m20260101_000001_create_user::Migration)]
    }
}
```

- `up` applies the change; `down` reverses it.
- Use `sea-orm-migration::schema::*` helpers such as `pk_auto`, `string`, `integer`, `timestamp_with_time_zone`.
- Use `manager.has_table`, `has_column`, and `has_index` for conditional DDL.
- Combine related DDL in one migration when it is one logical schema change.
- PostgreSQL migrations are atomic; MySQL and SQLite are not. Use an explicit transaction for multi-step data changes where supported.

## Run migrations

```bash
sea-orm-cli migrate up
sea-orm-cli migrate up -n 10
sea-orm-cli migrate down
sea-orm-cli migrate status
sea-orm-cli migrate fresh
sea-orm-cli migrate refresh
sea-orm-cli migrate reset
```

Programmatically:

```rust
use migration::{Migrator, MigratorTrait};

Migrator::up(&db, None).await?;
Migrator::down(&db, Some(1)).await?;
Migrator::status(&db).await?;
```

- `fresh` drops all tables and reapplies; never run it against shared data.
- `refresh` rolls back and reapplies; `reset` rolls back all applied migrations.
- Run migrations on application startup only when the deployment process expects it; many teams run them as a separate job.
- For a non-public PostgreSQL schema, set `set_schema_search_path("my_schema")` on `ConnectOptions` or pass `-s my_schema` to the CLI.

## Generate entities

```bash
sea-orm-cli generate entity \
  --database-url postgres://user:pass@localhost/app \
  --output-dir ./src/entity \
  --entity-format dense \
  --with-serde both
```

Useful flags:

- `--entity-format dense|compact|expanded|frontend`; use `dense` for SeaORM 2 features.
- `--with-serde none|serialize|deserialize|both`.
- `--date-time-crate chrono|time`.
- `--ignore-tables seaql_migrations`.
- `--include-hidden-tables` for tables starting with `_`.
- `--lib` to generate `lib.rs` instead of `mod.rs`.
- `--er-diagram` to emit a Mermaid ER diagram.
- `--experimental-preserve-user-modifications` to preserve manual edits to generated entities.

Generated entities are a starting point. Keep custom behavior in separate impl blocks or preserve it with the CLI flag.

## Entity-first schema sync

Enable both features:

```toml
sea-orm = { version = "2.0", features = ["schema-sync", "entity-registry", ...] }
```

Register and sync:

```rust
let db = Database::connect(url).await?;
db.get_schema_registry("my_crate::entity::*").sync(&db).await?;
```

The module path must match the crate name in `Cargo.toml`; `module_path!().split("::").next().unwrap()` is a runtime alternative. Or register explicitly:

```rust
db.get_schema_builder()
    .register(user::Entity)
    .register(profile::Entity)
    .sync(&db)
    .await?;
```

What `sync` does:

- Creates missing tables, columns, foreign keys, unique keys, and indexes.
- Orders table creation by foreign-key dependencies.
- Is idempotent: repeated runs converge to the same schema.
- Does not drop tables, columns, or foreign keys; dropping an index is the exception.
- Runs schema discovery every time; gate it by environment and do not run it unconditionally in production.

Use `apply` inside an initial migration:

```rust
let db = manager.get_connection();
db.get_schema_builder()
    .register(note::Entity)
    .apply(db)
    .await?;
```

`apply` does not check whether the objects already exist; the migration system ensures it runs once. `sync` checks and converges.

## Schema statements

Create a table from an entity:

```rust
use sea_orm::{DbBackend, Schema};

let schema = Schema::new(DbBackend::Postgres);
let stmt = schema.create_table_from_entity(user::Entity);
```

Create indexes from entity annotations:

```rust
let stmts = Schema::new(DbBackend::Postgres)
    .create_index_from_entity(indexes::Entity);
```

Create a PostgreSQL enum from an `ActiveEnum`:

```rust
use sea_orm::{DbBackend, Schema};

let schema = Schema::new(DbBackend::Postgres);
manager
    .create_type(
        schema
            .create_enum_from_active_enum::<Category>()
            .expect("Postgres only"),
    )
    .await?;
```

- `create_table_from_entity` does not create indexes; create them separately.
- PostgreSQL native enums must be created before the table that uses them.
- MySQL enums are column definitions and cannot be reused across tables.
- SQLite maps enums to strings.

## Seeding

```rust
use sea_orm_migration::prelude::*;

async fn up(&self, manager: &SchemaManager) -> Result<(), DbErr> {
    manager
        .create_table(/* ... */)
        .await?;

    let db = manager.get_connection();
    user::ActiveModel {
        name: Set("Admin".into()),
        email: Set("admin@example.com".into()),
        ..Default::default()
    }
    .insert(db)
    .await?;

    Ok(())
}
```

- Seed only deterministic reference data in migrations.
- Do not seed production users or secrets.
- Use a transaction for multi-row seeds when the backend supports it.
- For tests, prefer `SchemaBuilder::apply` plus test fixtures over running all migrations.

## Production rules

- Back up before destructive schema changes.
- Add nullable columns or defaults before making a column non-null.
- Create indexes concurrently on PostgreSQL for large tables when supported.
- Never edit an applied migration; add a new one.
- Keep `down` accurate enough for development; production rollback may still require a forward fix.
- Do not run `fresh`, `reset`, or unconditional `schema-sync` against production.
- Review generated SQL with `sea-orm-cli migrate status` and the migration's `up`/`down`.
