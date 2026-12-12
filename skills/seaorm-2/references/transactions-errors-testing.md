# Transactions, errors, and testing

Atomic writes, typed errors, and fast feedback are the difference between a demo and a maintainable service.

## Contents

- [Transactions](#transactions)
- [Isolation and access mode](#isolation-and-access-mode)
- [Errors](#errors)
- [Mock database](#mock-database)
- [SQLite integration tests](#sqlite-integration-tests)
- [Real-database tests](#real-database-tests)

## Transactions

### Closure API

```rust
use sea_orm::{DbErr, TransactionTrait};

db.transaction::<_, (), DbErr>(|txn| {
    Box::pin(async move {
        user::ActiveModel {
            name: Set("Bob".into()),
            email: Set("bob@example.com".into()),
            ..Default::default()
        }
        .save(txn)
        .await?;

        post::ActiveModel {
            user_id: Set(1),
            title: Set("Hello".into()),
            ..Default::default()
        }
        .save(txn)
        .await?;

        Ok(())
    })
})
.await?;
```

- Commits when the closure returns `Ok`; rolls back on `Err`.
- The closure returns a pinned boxed future because `async` closures are not stable.
- Use the transaction handle (`txn`) for every query that must be atomic.

### Begin and commit

```rust
let txn = db.begin().await?;

user::ActiveModel { /* ... */ }.save(&txn).await?;
post::ActiveModel { /* ... */ }.save(&txn).await?;

txn.commit().await?;
```

- Dropping an uncommitted transaction rolls it back.
- Use this form when a captured reference makes the closure lifetime impossible.

### Nested transactions

```rust
txn.transaction::<_, (), DbErr>(|nested| {
    Box::pin(async move {
        // SAVEPOINT
        Ok(())
    })
})
.await?;
```

- Nested transactions use `SAVEPOINT`.
- A failed nested transaction rolls back to the savepoint; the outer transaction can continue.
- Do not confuse a nested transaction with a separate connection; it is part of the outer transaction.

## Isolation and access mode

```rust
use sea_orm::{AccessMode, IsolationLevel, TransactionTrait};

let txn = db
    .begin_with_config(
        Some(IsolationLevel::Serializable),
        Some(AccessMode::ReadWrite),
    )
    .await?;
```

- Supported on MySQL and PostgreSQL.
- `ReadCommitted` is the usual default; `RepeatableRead` and `Serializable` are stricter.
- `ReadOnly` prevents writes in the transaction.
- Use `transaction_with_config` for the closure API.
- Do not raise isolation blindly; measure contention and deadlocks.

## Errors

```rust
use sea_orm::{DbErr, SqlErr};

match user::ActiveModel { /* ... */ }.insert(db).await {
    Ok(user) => user,
    Err(err) => match err.sql_err() {
        Some(SqlErr::UniqueConstraintViolation(_)) => {
            return Err(MyError::EmailAlreadyExists);
        }
        Some(SqlErr::ForeignKeyConstraintViolation(_)) => {
            return Err(MyError::InvalidReference);
        }
        _ => return Err(MyError::Database(err)),
    },
}
```

Common `SqlErr` variants:

- `UniqueConstraintViolation`
- `ForeignKeyConstraintViolation`
- `CheckConstraintViolation`
- `NotNullConstraintViolation`

2.0 error variants:

- `DbErr::PrimaryKeyNotSet` — `Update::one`/`Delete::one` without a primary key.
- `DbErr::BackendNotSupported` — for example `exec_with_returning_keys` on MySQL.
- `DbErr::AccessDenied` — RBAC `RestrictedConnection`.

Database-specific errors:

```rust
use sea_orm::{DbErr, RuntimeErr};

match err {
    DbErr::Exec(RuntimeErr::SqlxError(sqlx::Error::Database(e))) => {
        let code = e.code();
        // map driver-specific codes
    }
    _ => {}
}
```

- Do not expose raw SQL or driver messages to API clients.
- Log the `DbErr` with context; return a domain error.
- Do not use `unwrap()` or `expect()` in request handlers.

## Mock database

Enable the `mock` feature.

```rust
use sea_orm::{
    DatabaseBackend, MockDatabase, MockExecResult, Transaction,
    entity::prelude::*,
};

// `note` is a simple entity with only scalar fields: id, body.
#[tokio::test]
async fn finds_a_note() -> Result<(), DbErr> {
    let db = MockDatabase::new(DatabaseBackend::Postgres)
        .append_query_results([
            vec![note::Model {
                id: 1,
                body: "hello".into(),
            }],
        ])
        .append_exec_results([MockExecResult {
            last_insert_id: 1,
            rows_affected: 1,
        }])
        .into_connection();

    let note = note::Entity::find_by_id(1).one(&db).await?;
    assert_eq!(note.unwrap().body, "hello");

    // Optional: assert the generated SQL
    let log = db.into_transaction_log();
    assert!(matches!(&log[0], Transaction { .. }));
    Ok(())
}
```

- `append_query_results` supplies each select result in order.
- `append_exec_results` supplies insert/update/delete results.
- `into_transaction_log()` returns the generated SQL and values.
- Mock tests verify application logic and query construction, not database behavior.

## SQLite integration tests

```rust
use sea_orm::{Database, DbErr};

async fn setup() -> Result<sea_orm::DatabaseConnection, DbErr> {
    let db = Database::connect("sqlite::memory:").await?;
    db.get_schema_builder()
        .register(user::Entity)
        .register(profile::Entity)
        .apply(&db)
        .await?;
    Ok(db)
}

#[tokio::test]
async fn creates_a_user() -> Result<(), DbErr> {
    let db = setup().await?;
    // exercise repository functions with &db
    Ok(())
}
```

- Enable `sqlx-sqlite` and `runtime-tokio`; no TLS feature is needed.
- `SchemaBuilder` requires `schema-sync`; module-path registration also needs `entity-registry`.
- SQLite is fast and in-memory; it is not a substitute for PostgreSQL/MySQL-specific tests.
- SQLite does not support `u64`, some `ALTER TABLE` operations, or all native types.
- Use `sqlite::memory:` for isolation; each test gets a fresh database.

## Real-database tests

- Use Testcontainers or a CI service for PostgreSQL/MySQL behavior, migrations, native enums, arrays, `RETURNING`, and isolation.
- Run migrations before tests, or use a dedicated test schema.
- Keep integration tests behind a feature, profile, or test target.
- Do not run destructive `fresh`/`reset` against a shared developer database.
- Assert the behavior that matters: constraints, transactions, and queries, not just row counts.
