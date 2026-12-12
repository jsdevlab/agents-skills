# Connection, CRUD, and queries

This reference covers the everyday SeaORM 2 data path: connect, select, write, paginate, join, and shape results.

## Contents

- [Connect](#connect)
- [Select](#select)
- [Insert](#insert)
- [Update and save](#update-and-save)
- [Delete](#delete)
- [Pagination](#pagination)
- [Relations and loaders](#relations-and-loaders)
- [Custom selects](#custom-selects)
- [Aggregates and conditions](#aggregates-and-conditions)
- [JSON and raw SQL](#json-and-raw-sql)
- [Streaming](#streaming)

## Connect

```rust
use sea_orm::{ConnectOptions, Database, DatabaseConnection, DbErr};
use std::time::Duration;

let mut opt = ConnectOptions::new("postgres://user:pass@localhost/app");
opt.max_connections(100)
    .min_connections(5)
    .connect_timeout(Duration::from_secs(8))
    .acquire_timeout(Duration::from_secs(8))
    .idle_timeout(Duration::from_secs(8))
    .max_lifetime(Duration::from_secs(8))
    .sqlx_logging(false)
    .set_schema_search_path("my_schema");

let db: DatabaseConnection = Database::connect(opt).await?;
assert!(db.ping().await.is_ok());
db.close().await?;
```

- `Database::connect(url)` is enough for a quick start; use `ConnectOptions` for pools, timeouts, logging, and the Postgres schema search path.
- The pool is acquired per query; concurrent awaits can use multiple connections.
- `DatabaseConnection` is a struct in 2.0; clone it for shared application state.
- Close explicitly at shutdown when the process owns the connection.

## Select

```rust
use sea_orm::{ColumnTrait, EntityTrait, QueryFilter, QueryOrder};

// By primary key
let user: Option<user::Model> = user::Entity::find_by_id(1).one(db).await?;

// Composite key
let row = cake_filling::Entity::find_by_id((6, 8)).one(db).await?;

// Filter and order with the type-checked COLUMN constant
let users = user::Entity::find()
    .filter(user::COLUMN.name.contains("bob"))
    .filter(user::COLUMN.id.between(1, 100))
    .order_by_asc(user::COLUMN.id)
    .all(db)
    .await?;

// Unique key helper
let user = user::Entity::find_by_email("bob@example.com").one(db).await?;

// Composite unique key
let item = composite_a::Entity::find_by_pair((1, 2)).one(db).await?;
```

- `COLUMN` methods are type-specific: `StringColumn`, `NumericColumn`, `DateLikeColumn`, `ArrayColumn`, and so on.
- `Column` still exists and is useful for dynamic code, but it does not type-check values.
- `find_by_<unique_field>` and `filter_by_<unique_field>` are generated for `#[sea_orm(unique)]`.
- `find_by_<unique_key>` is generated for `#[sea_orm(unique_key = "name")]`.
- Use `Condition::all()`/`Condition::any()` for nested boolean expressions.
- Use `.apply_if(option, |query, value| ...)` for optional filters.
- Use `.has_related(Entity, condition)` for `EXISTS` filters across 1-1/1-N/M-N.

## Insert

```rust
use sea_orm::{
    ActiveModelTrait, EntityTrait, InsertManyResult, InsertResult, Set,
};

let user = user::ActiveModel {
    name: Set("Bob".into()),
    email: Set("bob@example.com".into()),
    ..Default::default()
}
.insert(db)
.await?;

// Get only the last insert id
let new_user = user::ActiveModel {
    name: Set("Alice".into()),
    email: Set("alice@example.com".into()),
    ..Default::default()
};
let res: InsertResult = user::Entity::insert(new_user).exec(db).await?;
let id = res.last_insert_id;

// Insert many
let user1 = user::ActiveModel {
    name: Set("A".into()),
    email: Set("a@example.com".into()),
    ..Default::default()
};
let user2 = user::ActiveModel {
    name: Set("B".into()),
    email: Set("b@example.com".into()),
    ..Default::default()
};
let res: InsertManyResult =
    user::Entity::insert_many([user1, user2]).exec(db).await?;
assert!(res.last_insert_id.is_some());
```

- `insert` returns the fresh `Model`.
- `insert_many` returns `InsertManyResult`; `last_insert_id` is `Option<_>` in 2.0.
- An empty `insert_many` is a no-op with `last_insert_id: None`; it is not an error.
- Use `on_conflict(...)` for upserts; `RecordNotInserted` is returned when nothing was inserted. Use `.try_insert()` to get `TryInsertResult::Conflicted` instead of an error.
- `exec_with_returning` returns full inserted models on PostgreSQL/SQLite; `exec_with_returning_keys` returns keys only.
- MySQL needs `mariadb-use-returning` for MariaDB `RETURNING`; do not assume it on MySQL.

## Update and save

```rust
use sea_orm::{ActiveModelTrait, Set};

let mut user: user::ActiveModel = user.into();
user.name = Set("Robert".into());
let user = user.update(db).await?;

// Force an unchanged field to be written
user.reset(user::Column::Email);
let user = user.update(db).await?;

// Reset all fields
user.reset_all();
let user = user.update(db).await?;
```

- `Model -> ActiveModel` marks existing fields `Unchanged`; assigning `Set` writes only changed columns.
- `reset(Column)` forces a field to `Set`; `reset_all()` forces every field.
- `save` decides insert vs update from the primary key and is the recommended default for upserts.
- `Update::one(active_model).validate()?` catches an unset primary key before `.build()`.
- `update_many()` updates rows without loading models; use `col_expr` for SQL expressions.
- PostgreSQL supports `eq_any` as a shorthand for `= ANY(...)`.

## Delete

```rust
use sea_orm::EntityTrait;

user::Entity::delete_by_id(1).exec(db).await?;
user::Entity::delete_many()
    .filter(user::COLUMN.email.contains("example.com"))
    .exec(db)
    .await?;
```

- `Delete::one(active_model).validate()?` is required in 2.0.
- `delete_many()` requires a filter unless you intend to delete every row.
- Prefer soft delete (`deleted_at`) when the application needs recovery or audit history.

## Pagination

```rust
use sea_orm::{EntityTrait, PaginatorTrait, QueryOrder};

let mut pages = user::Entity::find()
    .order_by_asc(user::COLUMN.id)
    .paginate(db, 50);

while let Some(users) = pages.fetch_and_next().await? {
    // users: Vec<user::Model>
}
```

Cursor pagination:

```rust
let mut cursor = user::Entity::find()
    .filter(user::COLUMN.name.contains("a"))
    .cursor_by(user::Column::Id);
cursor.after(100).before(1000);
let page = cursor.first(50).all(db).await?;
let last_page = cursor.last(50).all(db).await?;
```

- Offset pagination is simple but slower for deep pages.
- Cursor pagination requires a stable, ordered column (often the primary key); composite cursors are supported.
- Always add a deterministic `order_by` for pagination.

## Relations and loaders

```rust
// Lazy: extra round trip per parent
let fruits = cake.find_related(fruit::Entity).all(db).await?;

// Eager 1-1
let pairs = fruit::Entity::find()
    .find_also_related(cake::Entity)
    .all(db)
    .await?;

// Eager 1-N and M-N
let cakes = cake::Entity::find()
    .find_with_related(filling::Entity)
    .all(db)
    .await?;

// Batch loader: one extra query, no duplicated parent rows
let cakes = cake::Entity::find().all(db).await?;
let fillings = cakes.load_many(filling::Entity, db).await?;

// Entity Loader: nested ModelEx without N+1
let users = user::Entity::load()
    .with(profile::Entity)
    .with(post::Entity)
    .all(db)
    .await?;
```

- `find_with_related` returns `Vec<(Parent, Vec<Child>)>`.
- `find_also_related` returns `Vec<(Parent, Option<Child>)>`.
- `load_one`/`load_many` use a second query and avoid duplicating the parent side.
- `Entity::load()` uses joins for 1-1 and a data loader for 1-N/M-N; it returns `ModelEx`.
- For multi-hop relations, use `Linked` and `find_linked`/`find_also_linked`/`find_with_linked`.
- `has_related` filters parents via `EXISTS`; it is often clearer than a join when you only need existence.

## Custom selects

```rust
use sea_orm::{FromQueryResult, QuerySelect, sea_query::Expr};

#[derive(FromQueryResult)]
struct UserCount {
    name: String,
    post_count: i64,
}

let rows: Vec<UserCount> = user::Entity::find()
    .select_only()
    .column(user::Column::Name)
    .column_as(post::Column::Id.count(), "post_count")
    .left_join(post::Entity)
    .group_by(user::Column::Name)
    .into_model::<UserCount>()
    .all(db)
    .await?;
```

- `select_only()` clears the default column list.
- `column_as(expr, alias)` maps a custom expression to a struct field.
- `into_tuple()` selects a tuple without a named struct.
- `DerivePartialModel` selects only the fields of a partial model and can nest other partial or full models.
- Use `DerivePartialModel` for read models; keep entities for persistence.
- Use `join_rev` for an ad-hoc relation and `join_as` for aliases.

## Aggregates and conditions

```rust
use sea_orm::{ColumnTrait, EntityTrait, QueryFilter, QuerySelect};
use sea_orm::sea_query::{Expr, ExprTrait};

let total: Option<rust_decimal::Decimal> = order::Entity::find()
    .select_only()
    .column_as(order::Column::Total.sum(), "total")
    .into_tuple()
    .one(db)
    .await?;

let grouped: Vec<(i32, rust_decimal::Decimal)> = order::Entity::find()
    .select_only()
    .column(order::Column::CustomerId)
    .column_as(order::Column::Total.sum(), "total")
    .group_by(order::Column::CustomerId)
    .having(Expr::col("total").gt(100))
    .into_tuple()
    .all(db)
    .await?;
```

- `count`, `sum`, `avg`, `min`, `max` are available on columns.
- Use `group_by` and `having` for grouped aggregates.
- `Condition::all()`/`any()` can be nested; `apply_if` keeps optional filters fluent.
- Check the generated SQL with `.build(DbBackend::Postgres).to_string()` when a query is surprising.

## JSON and raw SQL

```rust
use sea_orm::{DbBackend, EntityTrait, FromQueryResult, raw_sql};

let json: Option<serde_json::Value> = user::Entity::find_by_id(1)
    .into_json()
    .one(db)
    .await?;

let ids = [2, 3, 4];
let users = user::Entity::find()
    .from_raw_sql(raw_sql!(
        Postgres,
        r#"SELECT "user"."id", "user"."email" FROM "user" WHERE "id" IN ({..ids})"#
    ))
    .all(db)
    .await?;
```

- `.into_json()` returns `serde_json::Value` from any select.
- `raw_sql!` supports `{id}` bindings and `{..ids}` array expansion.
- `FromQueryResult` maps raw SQL results to custom structs; `#[sea_orm(nested)]` composes nested results.
- `Statement::from_sql_and_values` is the lower-level binding API.
- Prefer the query builder; use raw SQL for database-specific queries, CTEs, and complex reporting.

## Streaming

```rust
use futures::TryStreamExt;

let mut stream = user::Entity::find().stream(db).await?;
while let Some(user) = stream.try_next().await? {
    // process one row at a time
}
```

- Streaming holds a connection until the stream is dropped.
- Do not start many streams against a small pool; each consumes a connection.
- Use `stream` for large exports and batch jobs, not for small queries.
