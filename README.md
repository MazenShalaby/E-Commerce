<div align="center">
<img width="30%" src="https://github.com/user-attachments/assets/886ade81-dd6e-48c0-a3ef-54714d3c1a0c" alt="E-Commerce"/>


**A Django online store with a searchable catalog, persistent shopping carts, discount coupons, PayPal checkout and background order emails.**

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14%2B-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-cache-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Celery](https://img.shields.io/badge/Celery-5.6-37814A?logo=celery&logoColor=white)](https://docs.celeryq.dev/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-broker-FF6600?logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-4-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/docs/4.3/)

[Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started) · [Roadmap](#roadmap)

</div>

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Troubleshooting](#troubleshooting)
- [Configuration reference](#configuration-reference)
- [URL map](#url-map)
- [Project structure](#project-structure)
- [Development tooling](#development-tooling)
- [Deployment notes](#deployment-notes)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Author](#author)

## Overview

E-Commerce is a server-rendered Django 6 application split into five focused apps: `accounts`, `inventory`, `cart`, `coupons` and `orders`. Shoppers browse and search a categorized catalog, fill a cart as a guest or a signed-in customer, apply a discount code and pay with PayPal, while a Celery worker sends the order confirmation email in the background. Staff manage the catalog, coupons and orders from the Django admin.

It runs on PostgreSQL, caches with Redis and uses RabbitMQ as the Celery broker. The project is under active development, and `develop` is the default branch.

## Features

### Catalog and search

- **Categories and products** with images, prices, descriptions, stock levels and auto-generated slugs. A navbar dropdown lists every category, and out-of-stock products cannot be added to the cart.
- **Full-text search** over product name, description and category name, using PostgreSQL `SearchVector` and `SearchRank`. Results are ranked by relevance and exclude out-of-stock items.
- **Fast pages**: product list, detail and search pages are cached in Redis for 30 minutes, queries use `select_related` / `prefetch_related`, and frequently filtered columns are indexed.

### Accounts

- **Email-based sign-in** with a custom `Account` user model (profile picture, age and gender).
- **Email activation**: new accounts stay inactive until the tokenized link in the activation email is opened.
- **Clear feedback** through Django's messages framework (success, info and error alerts).

### Cart and coupons

- **Guest carts** live in the session. **Signed-in carts** are stored in the database, with one unique line per product.
- **Automatic merge**: when a guest logs in, the session cart is folded into their saved cart through a `user_logged_in` signal.
- **Percentage coupons** with a validity window and an active flag. A coupon belongs to the cart (session for guests, database for customers) and is cleared when the cart becomes empty.
- **Live totals**: an item count in the navbar, and on the cart page the items total, any coupon discount, a flat $20 tax and the amount payable.

### Checkout and payments

- **Checkout form** prefilled for signed-in customers, with a dropdown of Egypt's governorates.
- **Orders** receive a unique 16-character reference, and every line keeps the unit price at the time of purchase.
- **PayPal Checkout** (JavaScript SDK, USD). Once the payment is captured, the order is marked as paid and the cart is emptied.
- **Order confirmation emails** are sent asynchronously by a Celery worker.

### Administration and tooling

- **Django admin** for accounts, categories, products, coupons, carts and orders, with inline line items, search and filters.
- **Django Debug Toolbar** and the **Silk** profiler are wired in for development.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Python 3.12+ (developed on 3.13), Django 6.0 |
| Database | PostgreSQL 14+ with `django.contrib.postgres` (full-text search), `psycopg` |
| Cache | Redis through `django-redis` |
| Background jobs | Celery 5.6 with a RabbitMQ broker |
| Payments | PayPal Checkout (JavaScript SDK) |
| Email | SMTP through Django's `EmailBackend` |
| Front end | Django templates, Bootstrap 4.3, Font Awesome 4.7, jQuery 3.4, `django-crispy-forms` with `crispy-bootstrap4` |
| Media | Pillow (`ImageField` uploads) |
| Diagnostics | `django-debug-toolbar`, `django-silk` |

## Architecture

### System overview

```mermaid
flowchart LR
    Browser["Browser"]
    PayPal["PayPal Checkout"]
    Django["Django application"]
    DB[("PostgreSQL")]
    Cache[("Redis cache")]
    Broker[["RabbitMQ"]]
    Worker["Celery worker"]
    SMTP["SMTP server"]

    Browser -->|HTTP| Django
    Browser -->|JavaScript SDK| PayPal
    Django --> DB
    Django --> Cache
    Django -->|queue task| Broker
    Broker --> Worker
    Worker --> DB
    Worker -->|order confirmation email| SMTP
    Django -->|activation email| SMTP
```

### How a purchase flows

1. A shopper browses or searches the catalog (`inventory`). Cached pages are served straight from Redis.
2. **Add to cart** stores the item in the session (guest) or the database (signed-in). Logging in merges a guest cart into the customer's cart.
3. On the cart page the shopper changes quantities, removes items and applies a coupon. Totals are always computed on the server.
4. **Checkout** (`/orders/create/`) validates the shipping form and saves an `Order` with one `OrderItem` per cart line.
5. The `order_created` task is queued on RabbitMQ, and a Celery worker emails the order reference to the customer.
6. The shopper pays on `/orders/payment/<order_id>/` with PayPal Checkout.
7. After the payment is captured in the browser, the shopper lands on `/orders/success/<order_id>/`, where the order is marked as paid and the cart is emptied.

### Data model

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
        string email UK
        string first_name
        string last_name
        bool is_active
    }
    Category {
        string name
        string slug UK
    }
    Product {
        string name
        string slug
        decimal price
        int quantity
        image image
    }
    Cart {
        datetime created_at
    }
    CartItem {
        int quantity
    }
    Coupon {
        string code UK
        datetime valid_from
        datetime valid_to
        int discount
        bool active
    }
    Order {
        string order_id UK
        string email
        string state_governorates
        bool paid
    }
    OrderItem {
        decimal price
        int quantity
    }
```

### Apps at a glance

| App | Responsibility | Key pieces |
| --- | --- | --- |
| `accounts` | Registration, email activation, login and logout | `Account` user model, `RegisterForm`, token-based activation |
| `inventory` | Catalog and discovery | `Category`, `Product`, list, detail and search views, Redis caching, categories context processor |
| `cart` | Guest and customer carts | `Cart` and `CartItem` models, `cart.cart.Cart` helper, login merge signal, cart context processor |
| `coupons` | Discount codes | `Coupon` model, apply view |
| `orders` | Checkout and payment | `Order` and `OrderItem` models, checkout form, PayPal pages, `order_created` Celery task |
| `e_commerce` | Project configuration | Settings, root URLs, WSGI/ASGI entry points, Celery app |

## Getting started

### Prerequisites

| Requirement | Version | Used for |
| --- | --- | --- |
| Python | 3.12 or newer (developed on 3.13) | Runtime |
| PostgreSQL | 14 or newer | Database and full-text search |
| Redis | Any recent version | Page and query cache. Product pages need it. |
| RabbitMQ | 3.13 | Celery broker. Placing an order needs it. |
| Docker (optional) | Any recent version | The quickest way to run the three services above |

### 1. Clone and install

```bash
git clone https://github.com/MazenShalaby/E-Commerce.git
cd E-Commerce

python -m venv .venv
source .venv/bin/activate        # macOS / Linux
.venv\Scripts\Activate.ps1       # Windows (PowerShell)

pip install -r requirements.txt
```

### 2. Start PostgreSQL, Redis and RabbitMQ

With Docker (skip any service you already run locally):

```bash
docker run -d --name ecommerce-postgres -p 5432:5432 -e POSTGRES_DB=e_commerce_project -e POSTGRES_PASSWORD=change-me postgres:16
docker run -d --name ecommerce-redis -p 6379:6379 redis:7-alpine
docker run -d --name ecommerce-rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.13.1-management
```

The RabbitMQ management UI is then available at <http://localhost:15672> (default login `guest` / `guest`).

### 3. Configure

Open `e_commerce/settings.py` and review the following. The [configuration reference](#configuration-reference) lists every setting.

- **Database**: set `PASSWORD` in `DATABASES` to your PostgreSQL password (`change-me` if you used the Docker command above). The project expects a database named `e_commerce_project` on `localhost:5432`, user `postgres`.
- **Email**: replace the SMTP credentials with your own. While developing, you can print emails to the terminal instead:

  ```python
  EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
  ```

- **PayPal**: in `templates/orders/order_payment.html`, set the `client-id` in the PayPal SDK `<script>` URL to your own sandbox client ID (create one under *Apps & Credentials* in the [PayPal Developer Dashboard](https://developer.paypal.com/dashboard/)), then pay with a sandbox buyer account.

### 4. Initialize the database

```bash
python manage.py migrate
python manage.py createsuperuser    # asks for an email address (the login) and a password
```

### 5. Run

Use two terminals, both with the virtual environment activated.

```bash
# Terminal 1: web server
python manage.py runserver
```

```bash
# Terminal 2: Celery worker (sends order confirmation emails)
celery -A e_commerce worker --loglevel=info --pool=solo
```

`--pool=solo` is required on Windows, where Celery's default prefork pool is unsupported. On macOS and Linux you can drop it. Checkout still completes when no worker is running, as long as RabbitMQ is up: the confirmation email simply waits in the queue.

### 6. Add some products

Sign in at <http://127.0.0.1:8000/admin/> with the superuser you just created, then add:

1. **Inventory → Categories**: the slug is generated for you.
2. **Inventory → Products**: name, price (up to 9999.99), stock quantity (0 to 100), description, image and category.
3. **Coupons → Codes** (optional): a code of up to 10 characters, a validity window, a discount from 0 to 100 (percent) and the *active* flag.

Then browse the store at <http://127.0.0.1:8000/inventory/product-list/>.

> **Heads up:** list, detail and search pages are cached for 30 minutes, so catalog changes can take a while to show up. To see them straight away, flush the cache:
>
> ```bash
> python manage.py shell -c "from django.core.cache import cache; cache.clear()"
> ```

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Product pages fail with a Redis connection error | Redis is not running or not reachable at `127.0.0.1:6379`. Start it (step 2). |
| Placing an order fails with a kombu / Celery `OperationalError` | RabbitMQ is not running. The task is published when the order is created, so the broker must be up. |
| `OperationalError` from PostgreSQL (connection refused, authentication failed) | PostgreSQL is not running, or the credentials in `DATABASES` do not match your server. |
| New products do not appear in the store | Pages are cached for 30 minutes. Flush the cache with the command in step 6. |
| The Celery worker does not start on Windows | Celery's default prefork pool is not supported on Windows. Use `--pool=solo`. |
| Activation or confirmation emails never arrive | Check the SMTP credentials, or switch to the console email backend and read the link from the terminal. Order emails print in the Celery worker's terminal. |

## Configuration reference

All settings live in `e_commerce/settings.py` unless stated otherwise.

| Area | Setting | Default in this repository | Notes |
| --- | --- | --- | --- |
| Secret key | `SECRET_KEY` | A development key | Generate a new one for any shared environment. |
| Database | `DATABASES` | PostgreSQL `e_commerce_project` on `localhost:5432`, user `postgres` | PostgreSQL is required because search uses `django.contrib.postgres`. |
| Cache | `CACHES` | `redis://127.0.0.1:6379/1` | Redis must be reachable. |
| Celery broker | `CELERY_BROKER_URL` (not set) | Celery's default: RabbitMQ at `amqp://guest:guest@localhost:5672//` | Add `CELERY_BROKER_URL` to use a different broker. The Celery app reads settings with the `CELERY_` prefix. |
| Email | `EMAIL_BACKEND`, `EMAIL_HOST*`, `EMAIL_PORT`, `DEFAULT_FROM_EMAIL` | SMTP relay (Brevo) | Use your own credentials, or the console backend while developing. |
| PayPal | `client-id` in `templates/orders/order_payment.html` | The author's client ID | Use your own sandbox ID when testing. Currency is USD. |
| Guest cart | `CART_SESSION_ID` | `"cart"` | Session key under which guest carts are stored. |
| Media | `MEDIA_URL`, `MEDIA_ROOT` | `/media/` served from `media/` (git-ignored) | Product images go to `media/product/images/`, profile pictures to `media/profile_picture/images/`. |
| Debugging | `DEBUG`, `INTERNAL_IPS` | `True`, `127.0.0.1` | The Debug Toolbar only appears for internal IPs while `DEBUG` is on. |

## URL map

| Path | Name | Purpose |
| --- | --- | --- |
| `/` | `home` | Home page |
| `/inventory/product-list/` | `product-list` | All products |
| `/inventory/product-list/<category_slug>/` | `categorized-product-list` | Products in one category |
| `/inventory/product-detail/<product_slug>/` | `product-detail` | Product page with the add-to-cart form |
| `/inventory/search/?query=…` | `product-search` | Full-text search |
| `/accounts/register/` | `register` | Sign up and receive an activation email |
| `/accounts/activate/<uid>/<token>/` | `activate` | Activate an account |
| `/accounts/login/` | `login` | Sign in |
| `/accounts/logout/` | `logout` | Sign out |
| `/cart/` | `cart-detail` | Cart, totals and coupon form |
| `/cart/add/<product_slug>/` | `product-add` | Add an item or update its quantity (POST) |
| `/cart/remove/<product_slug>/` | `product-remove` | Remove an item |
| `/coupons/apply/` | `coupon-apply` | Apply a coupon code. An empty or invalid code clears the current coupon (POST). |
| `/orders/create/` | `order-create` | Checkout form |
| `/orders/payment/<order_id>/` | `order-payment` | PayPal payment page |
| `/orders/success/<order_id>/` | `success-payment` | Marks the order as paid and empties the cart |
| `/admin/` | — | Django admin |
| `/silk/` | — | Silk request profiler (development) |

## Project structure

```text
.
├── accounts/        # Account model, registration, email activation, login and logout
├── cart/            # Session and database cart, totals, login merge signal, context processor
├── coupons/         # Percentage discount codes
├── e_commerce/      # Project package: settings, root URLs, WSGI/ASGI, Celery app
├── inventory/       # Categories, products, list/detail/search views, caching
├── orders/          # Checkout, orders, PayPal pages, Celery tasks
├── templates/       # Project templates: base, parts, accounts, inventory, cart, orders
├── static/          # CSS, JavaScript, fonts and images for the storefront theme
├── staticfiles/     # collectstatic output
├── media/           # User uploads (created at runtime, git-ignored)
├── manage.py
└── requirements.txt
```

## Development tooling

- **Django Debug Toolbar** shows SQL, cache, template and timing panels on `127.0.0.1` while `DEBUG = True`.
- **Silk** profiles every request (queries and timings) and serves its interface at `/silk/`.
- **Cache**: catalog pages use the default Redis cache (database `1`). Flush it with the command in [step 6](#6-add-some-products) whenever you want to see changes immediately.

## Deployment notes

The repository ships with development settings. Before deploying anywhere public:

- Set `DEBUG = False` and fill in `ALLOWED_HOSTS`.
- Generate a new `SECRET_KEY` and move every credential (database, SMTP, PayPal client ID) out of the source code and into environment variables. The values currently in `e_commerce/settings.py` are for local development only.
- Remove the Debug Toolbar and Silk, or restrict them to staff. Silk's interface is mounted at `/silk/` regardless of `DEBUG`.
- Run `python manage.py collectstatic`, serve `/static/` and `/media/` from your web server or object storage, and run Django under a production server such as Gunicorn (WSGI) or Daphne/Uvicorn (ASGI) behind HTTPS.
- Run the Celery worker as a managed service and point `CELERY_BROKER_URL` at your production broker.
- Check readiness with `python manage.py check --deploy`.

## Roadmap

- [ ] Customer accounts: address book and order history. Link `Order` to `Account` and normalize customer data instead of repeating it on every order.
- [ ] Let customers cancel an order.
- [ ] Verify PayPal payments on the server (Orders API or webhooks) instead of relying on the browser redirect, and restrict order pages to their owner.
- [ ] Decrement stock when an order is paid.
- [ ] Automated tests for models, cart and coupon math and the checkout flow, plus continuous integration.
- [ ] Environment-based configuration with a `.env.example`.
- [ ] Docker Compose for the web app, Celery worker, PostgreSQL, Redis and RabbitMQ.
- [ ] Pagination on product lists, and content pages for the About, Why Us and Testimonial links in the navbar.

## Contributing

Issues and pull requests are welcome.

1. Fork the repository and create a branch from `develop`, for example `feat/wishlist`.
2. Follow [Conventional Commits](https://www.conventionalcommits.org/), as in the project history: `feat(cart): …`, `fix(accounts): …`, `refactor(orders): …`.
3. Make sure `python manage.py check` passes, then open a pull request against `develop` that explains what changed and why.

## Author

**Mazen Shalaby**, [@MazenShalaby](https://github.com/MazenShalaby)
