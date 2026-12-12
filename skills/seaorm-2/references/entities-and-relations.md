# Entities, relations, and nested ActiveModel

SeaORM 2's dense entity format is the foundation for `COLUMN`, `ModelEx`, the Entity Loader, and nested ActiveModel saves.

## Contents

- [Dense entity format](#dense-entity-format)
- [Attributes](#attributes)
- [Primary keys](#primary-keys)
- [Relations](#relations)
- [Many-to-many](#many-to-many)
- [Linked and multi-hop](#linked-and-multi-hop)
- [Entity Loader and ModelEx](#entity-loader-and-modelex)
- [ActiveModelBehavior hooks](#activemodelbehavior-hooks)
- [Nested ActiveModel](#nested-activemodel)
- [Cascade and idempotence](#cascade-and-idempotence)

## Dense entity format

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

- `#[sea_orm::model]` is the 2.0 macro. It generates relation metadata and the nested model types.
- `#[derive(DeriveEntityModel)]` generates `Entity`, `Column`, `PrimaryKey`, `Model`, and `ActiveModel`.
- Keep the `ActiveModelBehavior` impl, even when empty.
- `#[sea_orm::compact_model]` is the 1.0-style format; it does not support the nested ActiveModel and Entity Loader features.
- `sea-orm-cli generate entity --entity-format dense` generates this format.

## Attributes

| Attribute | Purpose |
| --- | --- |
| `table_name`, `schema_name` | Map the entity to a table/schema |
| `rename_all` | Rename all columns (`snake_case`, `camelCase`, ...) |
| `column_name` | Override one column name |
| `column_type` | Override the SQL type (`Text`, `Decimal(Some((16, 4)))`, `JsonBinary`, ...) |
| `default_value`, `default_expr` | Defaults used by schema generation |
| `unique`, `indexed` | Single-column unique/index |
| `unique_key = "name"` | Composite unique key |
| `nullable` | Required with a custom type on an `Option<T>` |
| `select_as`, `save_as` | Cast on select/save (`citext` case) |
| `ignore` | Field maps to no column |
| `renamed_from` | Schema-sync column rename |
| `primary_key`, `auto_increment` | Primary key and auto-increment behavior |

- `column_type` is usually inferred from the Rust type; override it for `Text`, decimal precision, `JsonBinary`, `Cidr`, and similar.
- `unique_key` on multiple fields creates one composite unique index and generates `find_by_<name>` methods.
- Use signed integers for PostgreSQL portability; PostgreSQL has no native unsigned types.
- `u64` is not supported by SQLite; use `i64` or a string/bytes representation.

## Primary keys

```rust
// Auto-increment
#[sea_orm(primary_key)]
pub id: i32,

// Assigned key
#[sea_orm(primary_key, auto_increment = false)]
pub id: Uuid,

// Composite key
#[sea_orm(primary_key, auto_increment = false)]
pub cake_id: i32,
#[sea_orm(primary_key, auto_increment = false)]
pub filling_id: i32,
```

- Composite primary keys support up to 12 columns.
- `auto_increment` is false for composite keys.
- `find_by_id((6, 8))` works for composite keys.

## Relations

### One-to-one

```rust
// user.rs
#[sea_orm(has_one)]
pub profile: HasOne<super::profile::Entity>,

// profile.rs
#[sea_orm(unique)]
pub user_id: i32,
#[sea_orm(belongs_to, from = "user_id", to = "id")]
pub user: BelongsTo<super::user::Entity>,
```

- The inverse foreign key must be unique.
- For a nullable relation, use `BelongsTo<Option<Entity>>` and make the foreign-key field `Option<T>`.

### One-to-many

```rust
// user.rs
#[sea_orm(has_many)]
pub posts: HasMany<super::post::Entity>,

// post.rs
pub user_id: i32,
#[sea_orm(belongs_to, from = "user_id", to = "id")]
pub author: BelongsTo<super::user::Entity>,
```

- The inverse foreign key is not unique.
- Always define `belongs_to` on the side that owns the foreign key.

### Composite foreign keys

```rust
#[sea_orm(belongs_to, from = "(left_id, right_id)", to = "(left_id, right_id)")]
pub a: BelongsTo<super::composite_a::Entity>,
```

## Many-to-many

```rust
// cake.rs
#[sea_orm(has_many, via = "cake_filling")]
pub fillings: HasMany<super::filling::Entity>,

// filling.rs
#[sea_orm(has_many, via = "cake_filling")]
pub cakes: HasMany<super::cake::Entity>,

// cake_filling.rs
#[sea_orm(primary_key, auto_increment = false)]
pub cake_id: i32,
#[sea_orm(primary_key, auto_increment = false)]
pub filling_id: i32,
#[sea_orm(belongs_to, from = "cake_id", to = "id")]
pub cake: BelongsTo<super::cake::Entity>,
#[sea_orm(belongs_to, from = "filling_id", to = "id")]
pub filling: BelongsTo<super::filling::Entity>,
```

- The junction entity owns both `belongs_to` relations.
- Composite primary key is recommended; a surrogate key with a composite `unique_key` also works.
- Removing a many-to-many association deletes only the junction rows, not the related entities.

## Linked and multi-hop

```rust
pub struct CakeToFilling;

impl Linked for CakeToFilling {
    type FromEntity = cake::Entity;
    type ToEntity = filling::Entity;

    fn link(&self) -> Vec<RelationDef> {
        vec![
            cake_filling::Relation::Cake.def().rev(), // cake -> cake_filling
            cake_filling::Relation::Filling.def(),    // cake_filling -> filling
        ]
    }
}
```

- Use `Linked` when there is no direct relation or when the same entity is reachable by multiple paths.
- Join with `.join_linked(JoinType::LeftJoin, CakeToFilling)` or `.left_join_linked(...)`.
- Nested partial models can select a `Linked` relation with an alias matching the join.

## Entity Loader and ModelEx

```rust
let user = user::Entity::load()
    .filter_by_email("bob@sea-ql.org")
    .with(profile::Entity)
    .with(post::Entity)
    .one(db)
    .await?
    .unwrap();

// user is user::ModelEx; user.profile and user.posts are populated.
```

- `Entity::load()` is generated by `#[sea_orm::model]`.
- 1-1 relations use a join; 1-N/M-N use a data loader, avoiding N+1.
- `ModelEx` contains the base fields plus nested `ModelEx` values.
- `load()` supports `paginate(db, page_size)`.
- For plain `Model` and manual loading, use `LoaderTrait::load_one`/`load_many` or `find_with_related`.

## ActiveModelBehavior hooks

```rust
#[async_trait::async_trait]
impl ActiveModelBehavior for ActiveModel {
    fn new() -> Self {
        Self {
            uuid: Set(Uuid::new_v4()),
            ..Default::default()
        }
    }

    async fn before_save<C>(self, _db: &C, insert: bool) -> Result<Self, DbErr>
    where
        C: ConnectionTrait,
    {
        if self.price.as_ref() <= &0.0 {
            return Err(DbErr::Custom(format!(
                "invalid price, insert: {insert}"
            )));
        }
        Ok(self)
    }

    async fn after_save<C>(model: Model, _db: &C, _insert: bool) -> Result<Model, DbErr>
    where
        C: ConnectionTrait,
    {
        Ok(model)
    }

    async fn before_delete<C>(self, _db: &C) -> Result<Self, DbErr>
    where
        C: ConnectionTrait,
    {
        Ok(self)
    }

    async fn after_delete<C>(_model: Model, _db: &C) -> Result<Model, DbErr>
    where
        C: ConnectionTrait,
    {
        Ok(_model)
    }
}
```

- Add the `async-trait` crate to use these hooks.
- `before_save` and `after_save` run for insert and update; use `insert` to distinguish.
- `before_delete` and `after_delete` run around deletion.
- Inside a transaction, returning `Err` aborts the operation and rolls back the transaction.
- Keep the impl block even when empty.

## Nested ActiveModel

```rust
let user = user::ActiveModel::builder()
    .set_name("Bob")
    .set_email("bob@sea-ql.org")
    .set_profile(profile::ActiveModel::builder().set_picture("bob.jpg"))
    .add_post(
        post::ActiveModel::builder()
            .set_title("Hello")
            .add_tag(tag::ActiveModel::builder().set_tag("intro")),
    )
    .save(db)
    .await?;
```

What happens:

1. SeaORM walks the `ActiveModelEx` tree.
2. It determines the insert/update order from foreign keys.
3. It runs the operations in one transaction.
4. It returns the saved model with generated IDs and relations.

Rules:

- `set_*` sets a 1-1 or belongs-to child.
- `add_*` appends a 1-N or M-N child.
- `append` is non-destructive: existing children remain.
- `replace_all([...])` makes the collection exact; missing children are deleted.
- `save` on an unchanged ActiveModel is a no-op.
- `cascade_delete` deletes dependents in reverse dependency order.
- A nullable weak `belongs_to` is set to `NULL` instead of deleting the child.

Example change detection:

```rust
let mut user: user::ActiveModel = user.into();
user.posts[0].title = Set("New title".into());
user.posts[0].comments.push(
    comment::ActiveModel::builder().set_body("Nice post"),
);
user.save(db).await?;
```

Only the changed title and the new comment are written.

## Cascade and idempotence

- Prefer database `ON DELETE CASCADE` when the schema defines it; SeaORM can also cascade client-side.
- `cascade_delete` queries and deletes dependents in the correct order.
- For weak 1-N relations (nullable foreign key), the dependent row is kept and the foreign key becomes `NULL`.
- Saving the same ActiveModel twice should be a no-op; report a bug if it is not.
- Do not mix `replace_all` with a partially loaded nested model unless you intend to delete the missing children.
