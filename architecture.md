# Architecture

How the code is laid out, where to look for what, and how the pieces fit together at runtime.

← Back to the [knowledge base index](README.md)

- [File structure](#file-structure)
- [Where to look](#where-to-look)
- [High-level architecture](#high-level-architecture)
- [Startup sequence](#startup-sequence)
- [Layers](#layers)
  - [Apps](#apps)
  - [The cart helper](#the-cart-helper)
  - [Cross-cutting hooks](#cross-cutting-hooks)
- [Purchase flow](#purchase-flow)
- [Caching](#caching)
- [Background jobs](#background-jobs)
- [Front end](#front-end)
- [Development tooling](#development-tooling)
- [Deployment notes](#deployment-notes)

## File structure

```text
.
├── e_commerce/                # Project package
│   ├── settings.py            #   All configuration (single settings file)
│   ├── urls.py                #   Root URLconf: mounts each app, admin, silk, debug toolbar
│   ├── celery.py              #   Celery app (reads CELERY_* settings, autodiscovers tasks)
│   ├── __init__.py            #   Imports the Celery app so it loads with Django
│   └── asgi.py / wsgi.py      #   Server entry points
├── accounts/                  # Account model, registration, activation, login/logout
├── inventory/                 # Category/Product, list/detail/search views, categories context processor
├── cart/                      # Cart models, cart.py helper, login-merge signal, cart context processor
├── coupons/                   # Coupon model, apply/remove views
├── orders/                    # Order/OrderItem, checkout and PayPal views, Celery tasks
├── templates/
│   ├── base.html              #   Layout: navbar, alerts, footer, static assets
│   ├── parts/                 #   navbar.html, alerts.html
│   ├── accounts/  inventory/  cart/  orders/   # Per-app page templates
│   └── *.html                 #   Theme pages (home, about, why, testimonial, …)
├── static/                    # Theme CSS, JS, fonts and images
├── staticfiles/               # collectstatic output
├── media/                     # Uploads (runtime, git-ignored)
├── manage.py
├── requirements.txt
└── README.md + *.md           # This knowledge base
```

Each app follows the standard Django layout: `models.py`, `views.py`, `urls.py`, `forms.py`, `admin.py`, `migrations/`, `tests.py`, plus app-specific modules listed under [Layers](#layers).

## Where to look

| I want to… | Start here |
| --- | --- |
| Change a setting, service URL or credential | [e_commerce/settings.py](e_commerce/settings.py) |
| Add or change a route | The app's `urls.py`, mounted in [e_commerce/urls.py](e_commerce/urls.py) |
| Change cart math, tax or coupon application | [cart/cart.py](cart/cart.py) |
| Change what happens on login to the cart | [cart/signals.py](cart/signals.py) |
| Change search or catalog caching | [inventory/views.py](inventory/views.py) |
| Change checkout or payment flow | [orders/views.py](orders/views.py), [templates/orders/](templates/orders/) |
| Change the PayPal button or amount | [templates/orders/order_payment.html](templates/orders/order_payment.html) |
| Change the order email | [orders/tasks.py](orders/tasks.py) |
| Change the activation email | [accounts/views.py](accounts/views.py), `templates/accounts/account_activation_mail.html` |
| Change the navbar (cart count, categories) | [templates/parts/navbar.html](templates/parts/navbar.html) |
| Change admin screens | The app's `admin.py` |
| Change the schema | The app's `models.py`, then see [database.md › Migrations](database.md#migrations) |

## High-level architecture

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

- **Django** is a monolith serving HTML. Sessions are stored in PostgreSQL (the default database session backend).
- **Redis** is only a cache. Losing it loses nothing but speed, yet catalog pages error out while it is unreachable.
- **RabbitMQ + Celery** handle one job today: the order confirmation email.
- **PayPal** is reached only from the browser.

## Startup sequence

1. `manage.py` / `wsgi.py` / `asgi.py` set `DJANGO_SETTINGS_MODULE=e_commerce.settings`.
2. Importing the `e_commerce` package runs `e_commerce/__init__.py`, which imports `celery_app` so `@shared_task` functions bind to it.
3. Django loads `INSTALLED_APPS`. `CartConfig.ready()` imports [cart/signals.py](cart/signals.py), registering the `user_logged_in` receiver.
4. The middleware stack is built, ending with `SilkyMiddleware` and `DebugToolbarMiddleware`.
5. [e_commerce/urls.py](e_commerce/urls.py) mounts the apps; with `DEBUG=True` it also serves static and media files and the debug toolbar URLs.

The Celery worker (`celery -A e_commerce worker`) runs the same steps 1–3 in its own process, then autodiscovers `tasks.py` modules.

## Layers

The project uses plain Django MVT with function-based views. There is no separate service or repository layer, with one exception: the cart helper.

```text
URLconf → view function → (forms, cart helper, ORM models) → template
                       ↘ Celery task (async side effects)
```

### Apps

| App | Models | Views | Extras |
| --- | --- | --- | --- |
| `accounts` | `Account`, `AccountManager` | `register`, `login_view`, `logout_view`, `activate_registered_account` | `RegisterForm` |
| `inventory` | `Category`, `Product` | `product_list`, `product_detail`, `product_search` | `categories` context processor, caching |
| `cart` | `Cart`, `CartItem` | `cart_detail`, `product_add`, `product_remove` | `cart.cart.Cart` helper, `merge_cart` signal, `cart` context processor, `CartAddForm` |
| `coupons` | `Coupon` | `coupon_apply`, `coupon_remove` | `CouponApplyForm` |
| `orders` | `Order`, `OrderItem` | `order_create`, `order_payment`, `success_payment` | `OrderCreateForm`, `order_created` task |

Dependencies point one way: `orders` and `coupons` use `cart`; `cart` uses `inventory` and `coupons` models; `inventory` and `accounts` depend on nothing local (except `inventory.views` importing `CartAddForm`).

### The cart helper

[cart/cart.py](cart/cart.py) defines `Cart(request)`, the only way views and templates touch a cart. It hides whether the cart lives in the session (guest) or the database (customer) and exposes:

- mutation: `add()`, `remove()`, `clear()`, `merge_session_cart()`
- coupons: `coupon` (property), `set_coupon()`, `clear_coupon()`, `clear_coupon_if_cart_empty()`
- reading: `__iter__` (yields dicts with `product`, `price`, `quantity`, `total_price`, `update_item_quantity` form), `__len__`
- money: `get_total_price()`, `get_total_after_discount()`, `get_discounted_value()`, `get_sub_total()`

The rules it implements are documented in [business.md › Cart](business.md#cart).

### Cross-cutting hooks

| Hook | Runs | Effect |
| --- | --- | --- |
| `inventory.context_processors.categories` | Every template render | Adds `categories` (all categories) for the navbar dropdown |
| `cart.context_processors.cart` | Every template render | Adds `cart` (a `Cart(request)`); for signed-in users this does a `get_or_create` on the cart row |
| `cart.signals.merge_cart` | `user_logged_in` | Merges the guest cart into the customer cart |
| `MESSAGE_TAGS` | Messages framework | Maps `ERROR` to Bootstrap's `danger` class |

## Purchase flow

```mermaid
sequenceDiagram
    actor S as Shopper
    participant D as Django
    participant R as Redis
    participant Q as RabbitMQ / Celery
    participant P as PayPal

    S->>D: browse / search catalog
    D->>R: cached page or query?
    S->>D: POST /cart/add/<slug>/
    S->>D: POST /coupons/apply/
    S->>D: POST /orders/create/
    D->>D: save Order + OrderItems
    D->>Q: order_created.delay(order.id)
    D-->>S: redirect /orders/payment/<id>/
    Q-->>S: confirmation email
    S->>P: pay (JS SDK, capture)
    S->>D: GET /orders/success/<id>/
    D->>D: paid = True, clear cart
```

## Caching

Catalog views use two layers of Redis caching (database `1`):

| View | Page cache (`@cache_page`) | Low-level key | Key TTL |
| --- | --- | --- | --- |
| `product_list` | 30 min | `products_all` / `products_<category_slug>` | 30 min |
| `product_detail` | 30 min | `product_<product_slug>` | 30 min |
| `product_search` | 30 min | `search_<query>` (result + count) | 15 min |

- There is **no invalidation**: admin edits appear only after the TTL expires or the cache is flushed.
- The low-level keys store pickled querysets/instances.
- The page cache varies on the `Cookie` header (the session is read by the cart context processor), so pages are effectively cached per visitor session.

## Background jobs

- Broker: RabbitMQ at Celery's default URL (no `CELERY_BROKER_URL` set). No result backend.
- Tasks: `orders.tasks.order_created(order_id)` loads the order and sends a plain-text email to `order.email`.
- Publishing happens inside the request (`.delay()`), so a down broker fails checkout; a down worker only delays the email.

## Front end

- Django templates extending `base.html`, Bootstrap 4.3, Font Awesome 4.7, jQuery 3.4, all served from `static/`.
- Forms rendered with `django-crispy-forms` (`bootstrap4` pack).
- No build step and no JavaScript framework. The only significant script is the PayPal SDK button on the payment page.

## Development tooling

- **Django Debug Toolbar**: SQL, cache, template and timing panels on `127.0.0.1` while `DEBUG = True`.
- **Silk**: profiles every request and serves its UI at `/silk/` (mounted regardless of `DEBUG`).

## Deployment notes

The repository ships with development settings. Before deploying anywhere public:

- Set `DEBUG = False` and fill in `ALLOWED_HOSTS`.
- Generate a new `SECRET_KEY` and move every credential (database, SMTP, PayPal client ID) out of source code into environment variables.
- Remove the Debug Toolbar and Silk, or restrict them to staff.
- Run `python manage.py collectstatic`, serve `/static/` and `/media/` from the web server or object storage, and run Django under Gunicorn (WSGI) or Daphne/Uvicorn (ASGI) behind HTTPS.
- Run the Celery worker as a managed service and set `CELERY_BROKER_URL`.
- Close the payment gaps listed in [business.md › Known gaps](business.md#known-gaps).
- Check readiness with `python manage.py check --deploy`.
