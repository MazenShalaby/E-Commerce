# Database

Schema, relationships, constraints, non-database storage and how migrations are managed.

← Back to the [knowledge base index](README.md)

- [Engine and connection](#engine-and-connection)
- [Entity relationship diagram](#entity-relationship-diagram)
- [Tables](#tables)
- [Relationships and delete behavior](#relationships-and-delete-behavior)
- [Data outside PostgreSQL](#data-outside-postgresql)
- [Migrations](#migrations)
- [Gotchas](#gotchas)

## Engine and connection

- **PostgreSQL 14+** via `psycopg` (v3). `django.contrib.postgres` is installed because product search uses `SearchVector` / `SearchQuery` / `SearchRank`, so **SQLite is not supported** (the `db.sqlite3` file in the repo is a leftover and is not used).
- Connection: database `e_commerce_project`, user `postgres`, `localhost:5432` (see `DATABASES` in [e_commerce/settings.py](e_commerce/settings.py)).
- Time zone: `UTC`, `USE_TZ = True`; all timestamps are stored timezone-aware.

## Entity relationship diagram

```mermaid
erDiagram
    Account ||--o| Cart : owns
    Coupon |o--o{ Cart : "applied to"
    Cart ||--o{ CartItem : contains
    Category ||--o{ Product : groups
    Product ||--o{ CartItem : "added as"
    Order ||--o{ OrderItem : includes
    Product ||--o{ OrderItem : "purchased as"

    Account {
        int id PK
        string email UK
        string first_name
        string last_name
        int age
        string gender
        image profile_picture
        bool is_active
        bool is_staff
        bool is_admin
        bool is_superuser
        datetime date_joined
        datetime last_login
    }
    Category {
        int id PK
        string name
        string slug UK
    }
    Product {
        int id PK
        string name
        string slug
        decimal price
        int quantity
        text description
        image image
        int category_id FK
        datetime created_at
        datetime updated_at
    }
    Cart {
        int id PK
        int user_id FK, UK
        int coupon_id FK
        datetime created_at
    }
    CartItem {
        int id PK
        int cart_id FK
        int product_id FK
        int quantity
    }
    Coupon {
        int id PK
        string code UK
        datetime valid_from
        datetime valid_to
        int discount
        bool active
        datetime created_at
        datetime updated_at
    }
    Order {
        int id PK
        string order_id UK
        string email
        string first_name
        string last_name
        string state_governorates
        string city
        string street
        int postal_code
        bool paid
        datetime created_at
        datetime updated_at
    }
    OrderItem {
        int id PK
        int order_id FK
        int product_id FK
        decimal price
        int quantity
    }
```

`Order` has no link to `Account`; the customer is identified only by the email typed at checkout.

## Tables

Table names follow Django's `<app>_<model>` default.

### `accounts_account`

Custom user model (`AUTH_USER_MODEL = "accounts.Account"`), `AbstractBaseUser` + `PermissionsMixin`.

| Field | Type | Notes |
| --- | --- | --- |
| `email` | `EmailField(50)` | **Unique**; the login (`USERNAME_FIELD`) |
| `first_name`, `last_name` | `CharField(250)` | Required |
| `age` | `PositiveIntegerField` | Nullable |
| `gender` | `CharField(6)` | `M` / `F`, nullable |
| `profile_picture` | `ImageField` | Uploaded to `profile_picture/images/` |
| `is_active` | `bool` | Default `False` until email activation |
| `is_staff`, `is_admin`, `is_superuser` | `bool` | Default `False` |
| `date_joined` | `DateTimeField` | `auto_now_add` |
| `last_login` | `DateTimeField` | `auto_now` (updates on every save) |

### `inventory_category`

| Field | Type | Notes |
| --- | --- | --- |
| `name` | `CharField(250)` | Indexed |
| `slug` | `SlugField(250)` | **Unique**, indexed, auto-filled from `name` |

Ordering: `name`.

### `inventory_product`

| Field | Type | Notes |
| --- | --- | --- |
| `name` | `CharField(250)` | Indexed |
| `slug` | `SlugField(250)` | Indexed, auto-filled from `name`, **not unique** |
| `price` | `DecimalField(6, 2)` | Max `9999.99` |
| `quantity` | `PositiveIntegerField` | Stock, validated 0–100, default `0` |
| `description` | `TextField(1500)` | Indexed (B-tree) |
| `image` | `ImageField` | Uploaded to `product/images/` |
| `category` | FK → `Category` | `related_name='category_products'`, `CASCADE` |
| `created_at` / `updated_at` | `DateTimeField` | `-created_at` indexed |

Ordering: `-created_at`.

### `cart_cart`

| Field | Type | Notes |
| --- | --- | --- |
| `user` | One-to-one → `Account` | `related_name='cart'`, `CASCADE` |
| `coupon` | FK → `Coupon` | Nullable, `SET_NULL` |
| `created_at` | `DateTimeField` | `auto_now_add` |

### `cart_cartitem`

| Field | Type | Notes |
| --- | --- | --- |
| `cart` | FK → `Cart` | `related_name='items'`, `CASCADE` |
| `product` | FK → `Product` | `CASCADE` |
| `quantity` | `PositiveIntegerField` | Default `1` |

Constraint `unique_product_per_cart` on (`cart`, `product`).

### `coupons_coupon`

| Field | Type | Notes |
| --- | --- | --- |
| `code` | `CharField(10)` | **Unique** |
| `valid_from`, `valid_to` | `DateTimeField` | Validity window |
| `discount` | `IntegerField` | Percent, validated 0–100 |
| `active` | `bool` | Required |
| `created_at` / `updated_at` | `DateTimeField` | |

Ordering: `-created_at`. Shown in the admin as "codes".

### `orders_order`

| Field | Type | Notes |
| --- | --- | --- |
| `order_id` | `CharField(16)` | **Unique**, indexed; random letters + digits generated on create |
| `email`, `first_name`, `last_name` | `EmailField`, `CharField(25)` × 2 | Copied from the checkout form |
| `state_governorates` | `CharField(50)` | One of `Order.EgyptGovernorates` (27 values), nullable |
| `city` | `CharField(30)` | |
| `street` | `CharField(250)` | |
| `postal_code` | `PositiveIntegerField` | Leading zeros are lost |
| `paid` | `bool` | Default `False`, indexed |
| `created_at` / `updated_at` | `DateTimeField` | `-created_at` indexed |

Ordering: `-created_at`.

### `orders_orderitem`

| Field | Type | Notes |
| --- | --- | --- |
| `order` | FK → `Order` | `related_name='order_items'`, `CASCADE` |
| `product` | FK → `Product` | `related_name='product_items'`, `CASCADE` |
| `price` | `DecimalField(6, 2)` | Unit price frozen at checkout |
| `quantity` | `PositiveIntegerField` | Default `1` |

## Relationships and delete behavior

| Deleting a… | Also deletes | Sets to null |
| --- | --- | --- |
| `Account` | Its `Cart` and `CartItem`s | – |
| `Category` | All its `Product`s, and through them their `CartItem`s and `OrderItem`s | – |
| `Product` | `CartItem`s and **`OrderItem`s** referencing it | – |
| `Coupon` | – | `Cart.coupon` |
| `Order` | Its `OrderItem`s | – |

## Data outside PostgreSQL

| Store | What | Shape |
| --- | --- | --- |
| Session (`django_session` table) | Guest cart and guest coupon | `{"cart": {"<product_id>": {"quantity": 2, "price": "50.00"}}, "coupon_id": 3}` |
| Redis, DB `1` | Page cache and catalog keys | See [architecture.md › Caching](architecture.md#caching) |
| `media/` on disk | Product images, profile pictures | `media/product/images/`, `media/profile_picture/images/` |
| RabbitMQ | Pending Celery tasks | Transient |

## Migrations

| App | Migrations |
| --- | --- |
| `accounts` | `0001_initial` |
| `inventory` | `0001_initial`, `0002_product_quantity` |
| `cart` | `0001_initial`, `0002_cartitem_unique_product_per_cart`, `0003_cart_coupon` |
| `coupons` | `0001_initial`, `0002_alter_coupon_code` |
| `orders` | `0001_initial` … `0007_alter_order_street` (includes a removed `OrderPayment` model) |

Workflow:

```bash
python manage.py makemigrations <app>     # after editing models.py
python manage.py sqlmigrate <app> <number> # review the SQL
python manage.py migrate
```

- Commit migration files together with the model change, in the same commit.
- Never edit a migration that is already on `develop`; add a new one.
- Name non-trivial migrations: `makemigrations <app> --name add_order_account`.

## Gotchas

- **Product slugs are not unique**, but `product-detail`, `product-add` and `product-remove` look products up by slug. Two products with the same name cause `MultipleObjectsReturned` (`500`). Add `unique=True` or include the id in the URL.
- **Deleting a product deletes order history** (`OrderItem.product` is `CASCADE`). Prefer `PROTECT` or `SET_NULL`, or soft-delete products.
- `Account.last_login` uses `auto_now`, so it changes on *any* save, not just logins.
- The B-tree index on `Product.description` does not help full-text search; a `GinIndex` on a `SearchVector` would.
- `Order.order_id` collisions are checked in `save()` with a retry loop, but the field default already generates a value, so the loop only runs if the field is blanked.
