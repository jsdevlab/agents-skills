# Features, types, and SeaORM 2 changes

## Contents

- [Version and MSRV](#version-and-msrv)
- [Cargo features](#cargo-features)
- [Column type mappings](#column-type-mappings)
- [Enums](#enums)
- [Newtypes](#newtypes)
- [JSON](#json)
- [SeaORM 2 changes from 1.0](#seaorm-2-changes-from-10)
- [Upgrade checklist](#upgrade-checklist)
- [Pitfalls](#pitfalls)

## Version and MSRV

- SeaORM 2.x; the current docs and repository at the time of writing are `2.0.4`.
- `sea-orm` 2.0.4 declares `rust-version = "1.94.0"`.
- `sea-orm-cli` and `sea-orm-migration` should be 2.x when the runtime crate is 2.x.
- Pin `sea-orm = "2.0"` (or a tighter patch) and verify with `cargo tree -i sea-orm`.

## Cargo features

```toml
sea-orm = { version = "2.0", features = [
    "sqlx-postgres",          # exactly one driver family
    "runtime-tokio-rustls",   # or runtime-tokio-native-tls
    "macros",
] }
```

| Area | Feature | Notes |
| --- | --- | --- |
| Driver | `sqlx-postgres` | PostgreSQL |
| Driver | `sqlx-mysql` | MySQL and MariaDB |
| Driver | `sqlx-sqlite` | SQLite |
| Driver | `sqlx-all` | All SQLx drivers; usually too broad |
| Runtime | `runtime-tokio` | No TLS; SQLite |
| Runtime | `runtime-tokio-rustls` | Tokio + rustls |
| Runtime | `runtime-tokio-native-tls` | Tokio + platform TLS |
| Core | `macros` | Derive macros; default |
| Core | `stream` | Streaming selects; default |
| Debug | `debug-print` | Print SQL to the logger |
| Test | `mock` | `MockDatabase` |
| Workflow | `schema-sync` | `SchemaBuilder`, entity-first sync |
| Workflow | `entity-registry` | Module-path entity discovery |
| Types | `with-json`, `with-chrono`, `with-time`, `with-uuid`, `with-rust_decimal`, `with-bigdecimal`, `with-ipnetwork`, `with-jiff` | Enable only what the model uses |
| Postgres | `postgres-array`, `postgres-vector`, `with-arrow` | PostgreSQL-specific |
| Other | `rbac`, `seaography`, `mariadb-use-returning`, `sqlite-use-returning-for-3_35` | Feature-specific |

- Default features include `macros`, `with-json`, `with-chrono`, `with-rust_decimal`, `with-uuid`, `with-time`, `sqlite-use-returning-for-3_35`, and `stream`.
- If you use `default-features = false`, add back everything the model needs.
- `runtime-async-std` still exists in the crate, but the docs mark async-std as deprecated; use Tokio.
- `sea-orm-sync` is a separate crate for synchronous/Rusqlite use; do not mix it into an async app without a reason.

## Column type mappings

| Rust type | Typical database type | Notes |
| --- | --- | --- |
| `String` | `varchar`/`char` | Use `column_type = "Text"` for unbounded text |
| `i8`/`i16`/`i32`/`i64` | `tinyint`/`smallint`/`int`/`bigint` | Preferred for portability |
| `u8`/`u16`/`u32`/`u64` | unsigned MySQL types | PostgreSQL has no native unsigned types |
| `f32`/`f64` | `float`/`double` | |
| `bool` | `boolean` | |
| `Vec<u8>` | `blob`/`bytea` | |
| `DateTimeUtc` | `timestamp with time zone` | `with-chrono` |
| `Date`/`Time` | `date`/`time` | `with-chrono` |
| `Uuid` | `uuid`/`binary(16)` | `with-uuid` |
| `Json` | `json`/`jsonb` | `with-json` |
| `Decimal` | `decimal`/`numeric` | `with-rust_decimal`; specify precision |
| `Vec<T>` | array (PostgreSQL) | `postgres-array` |
| `PgVector` | `vector` (PostgreSQL) | `postgres-vector` |
| `IpNetwork` | `inet`/`cidr` (PostgreSQL) | `with-ipnetwork` |
| `ChronoUnixTimestamp` | `bigint` | 2.0 wrapper |

- Override inferred types with `#[sea_orm(column_type = "...")]`.
- For a custom type on `Option<T>`, also set `nullable`.
- `u64` is unsupported on SQLite; use `i64` or a string/bytes representation.
- Use `Decimal(Some((precision, scale)))` for money and exact numeric values.

## Enums

```rust
use sea_orm::entity::prelude::*;

#[derive(EnumIter, DeriveActiveEnum)]
#[sea_orm(
    rs_type = "String",
    db_type = "String(StringLen::None)",
    rename_all = "camelCase"
)]
pub enum Category {
    BigTask,
    SmallWork,
}
```

- `string_value` maps a variant to a database string; `num_value` maps to an integer.
- Native database enums use `db_type = "Enum"` and `enum_name = "..."`.
- PostgreSQL requires `CREATE TYPE` before the table; use `Schema::create_enum_from_active_enum::<T>()`.
- MySQL enums are column definitions; SQLite stores strings.
- `DeriveValueType` with `value_type = "String"` is a lighter option for client-side string enums; implement `FromStr`/`Display` or provide `from_str`/`to_str`.
- An empty `Relation` enum is no longer required for an entity without relations in 2.0.

## Newtypes

```rust
#[derive(Clone, Debug, PartialEq, Eq, DeriveValueType)]
pub struct UserId(pub i64);
```

- `DeriveValueType` implements `From<T> for Value`, `TryGetable`, `ValueType`, and `Nullable`.
- Wrapped integer types can be primary keys in 2.0.
- `Vec<T>` newtypes are PostgreSQL arrays; for a backend-generic array, use a JSON wrapper with `FromJsonQueryResult`.
- A string-like struct can use `#[sea_orm(value_type = "String", column_type = "Text")]` with `Display`/`FromStr`.

## JSON

```rust
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, FromJsonQueryResult)]
pub struct Metadata {
    pub key: String,
    pub value: String,
}
```

- `Json` is `serde_json::Value`.
- `FromJsonQueryResult` maps a custom struct to a JSON column.
- `Option<Metadata>` is a nullable JSON column; PostgreSQL can use `column_type = "JsonBinary"`.
- `Vec<Metadata>` stores a JSON array.
- `ActiveModel::from_json` and `set_from_json` convert input without requiring every field; missing fields become `NotSet`.
- `into_json()` returns JSON from any select.

## SeaORM 2 changes from 1.0

- `DatabaseConnection` is a struct wrapping an inner enum, not an enum.
- Dense entity format: `#[sea_orm::model]` + `#[derive(DeriveEntityModel)]`.
- `compact_model` is the 1.0-style compact format; it does not support `ModelEx`, `ActiveModelEx`, or nested `save`.
- `COLUMN` constants: type-aware column expressions.
- Unique-key helpers: `find_by_<field>`, `filter_by_<field>`, `find_by_<key>`.
- Entity Loader: `Entity::load()` returns `ModelEx`.
- Nested ActiveModel: `ActiveModelEx`, builders, `save`, `replace_all`, cascade delete.
- `insert_many` returns `InsertManyResult`; `last_insert_id` is `Option`; empty input is allowed.
- `Update::one` and `Delete::one` require `.validate()?`.
- New `DbErr` variants replace panics: `PrimaryKeyNotSet`, `BackendNotSupported`, `AccessDenied`.
- `exec_with_returning` is typed; `exec_with_returning_many` is deprecated.
- `raw_sql!` supports `{id}` and `{..ids}`.
- `has_related` filters with `EXISTS`.
- `eq_any` is available on PostgreSQL.
- Entity-first schema sync with `schema-sync` and `entity-registry`.
- `ActiveEnum` no longer needs an empty `Relation` enum.
- MSRV is 1.94 for 2.0.4.

## Upgrade checklist

- [ ] Bump `sea-orm`, `sea-orm-cli`, and `sea-orm-migration` together to 2.x.
- [ ] Verify Rust meets the 2.0 MSRV.
- [ ] Replace enum-style `DatabaseConnection` matching with methods on the struct.
- [ ] Add `.validate()?` to `Update::one`/`Delete::one` calls.
- [ ] Update `insert_many` code for `Option` last insert id and empty input.
- [ ] Replace `exec_with_returning_many` with the typed `exec_with_returning`.
- [ ] Decide whether to migrate entities to the dense `#[sea_orm::model]` format.
- [ ] Check native types, arrays, `RETURNING`, and enum DDL on each backend.
- [ ] Re-run migrations and integration tests against the real database.
- [ ] Review SQL logging and removed panics.

## Pitfalls

- **`u64` on SQLite** is unsupported; use `i64`.
- **Unsigned integers on PostgreSQL** are not native; prefer signed types.
- **Custom `column_type` on `Option<T>`** needs `nullable`.
- **`compact_model` lacks nested ActiveModel**; use `#[sea_orm::model]`.
- **`schema-sync` is not a migration system**: it does not drop tables/columns/foreign keys and drops indexes in some cases.
- **Entity-first `sync` in production** runs schema discovery; gate it.
- **MySQL/MariaDB `RETURNING`** is not universal; enable `mariadb-use-returning` only where supported.
- **Native enums** require PostgreSQL `CREATE TYPE` before the table.
- **JSON vs JSONB** differ on PostgreSQL; choose deliberately.
- **N+1 queries** hide in per-row relation access; use the Entity Loader or batched loaders.
- **Nested `replace_all`** deletes missing children; use `append` for non-destructive changes.
