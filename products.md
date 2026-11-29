# Product

What the store does, the words we use for it, every URL it exposes and how to run it locally.

← Back to the [knowledge base index](README.md)

- [Overview](#overview)
- [Features](#features)
- [Domain concepts](#domain-concepts)
- [HTTP API](#http-api)
  - [Error mapping](#error-mapping)
- [Run the service](#run-the-service)
  - [Troubleshooting](#troubleshooting)
- [Configuration reference](#configuration-reference)
- [Roadmap](#roadmap)

## Overview

E-Commerce is a server-rendered Django 6 online store. Shoppers browse and search a categorized catalog, fill a cart as a guest or as a signed-in customer, apply a discount code and pay with PayPal. A Celery worker sends the order confirmation email in the background. Staff manage the catalog, coupons, carts and orders from the Django admin.

It runs on PostgreSQL, caches with Redis and uses RabbitMQ as the Celery broker. The project is under active development, and `develop` is the default branch.

## Features

### Catalog and search

- **Categories and products** with images, prices, descriptions, stock levels and auto-generated slugs. A navbar dropdown lists every category.
- **Full-text search** over product name, description and category name (PostgreSQL `SearchVector` / `SearchRank`), ranked by relevance. Out-of-stock products are excluded.
- **Fast pages**: list, detail and search pages are cached in Redis. See [architecture.md › Caching](architecture.md#caching).

### Accounts

- **Email-based sign-in** with a custom `Account` user model (profile picture, age, gender).
- **Email activation**: new accounts stay inactive until the tokenized link in the activation email is opened.
- **Feedback** through Django's messages framework (success, info and error alerts).

### Cart and coupons

- **Guest carts** live in the session. **Customer carts** are stored in the database.
- **Automatic merge**: a guest cart is folded into the customer's saved cart on login.
- **Percentage coupons** with a validity window and an active flag.
- **Live totals**: item count in the navbar; items total, discount, flat tax and amount payable on the cart page.

### Checkout and payments

- **Checkout form**, prefilled for signed-in customers, with a dropdown of Egypt's governorates.
- **Orders** get a unique 16-character reference; each line keeps the unit price at purchase time.
- **PayPal Checkout** (JavaScript SDK, USD). After capture the order is marked as paid and the cart is emptied.
- **Order confirmation emails** sent asynchronously by Celery.

The exact rules behind each of these (pricing math, coupon validity, merge behavior) are in [business.md](business.md).

## Domain concepts

| Term | Meaning | Lives in |
| --- | --- | --- |
| **Account** | A registered customer or staff user. Signs in with an email address. Inactive until activated. | `accounts.Account` |
| **Category** | A group of products, addressed by a unique slug. | `inventory.Category` |
| **Product** | Something for sale: price, stock quantity, image, description. | `inventory.Product` |
| **Stock** | `Product.quantity`. A product with stock `0` is *out of stock*. | `inventory.Product.quantity` |
| **Guest cart** | A cart held in the session under the `cart` key, for anonymous shoppers. | Session store |
| **Customer cart** | A cart saved in the database, one per account. | `cart.Cart`, `cart.CartItem` |
| **Cart helper** | The `cart.cart.Cart` class. One API over both cart kinds; every view uses it. | [cart/cart.py](cart/cart.py) |
| **Coupon** | A percentage discount code with a validity window and an active flag. | `coupons.Coupon` |
| **Order** | A placed purchase with shipping details and a `paid` flag. | `orders.Order` |
| **Order reference** | `Order.order_id`, the random 16-character code shown to customers and emailed to them. Not the same as the database primary key. | `orders.Order.order_id` |
| **Order line** | One product in an order, with the unit price frozen at checkout. | `orders.OrderItem` |
| **Sub total** | The amount payable: discounted items total plus the flat tax. | `Cart.get_sub_total()` |

## HTTP API

The store is server-rendered HTML; there is no JSON API. Every route below returns a page or a redirect.

| Method | Path | Name | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/` | `home` | – | Home page |
| GET | `/inventory/product-list/` | `product-list` | – | All products |
| GET | `/inventory/product-list/<category_slug>/` | `categorized-product-list` | – | Products in one category |
| GET | `/inventory/product-detail/<product_slug>/` | `product-detail` | – | Product page with the add-to-cart form |
| GET | `/inventory/search/?query=…` | `product-search` | – | Full-text search |
| GET, POST | `/accounts/register/` | `register` | Anonymous only | Sign up; sends an activation email |
| GET | `/accounts/activate/<user_id_64>/<token>/` | `activate` | – | Activate an account, then redirect to login |
| GET, POST | `/accounts/login/` | `login` | Anonymous only | Sign in (merges the guest cart) |
| GET | `/accounts/logout/` | `logout` | – | Sign out |
| GET | `/cart/` | `cart-detail` | – | Cart, totals and coupon form |
| POST | `/cart/add/<product_slug>/` | `product-add` | – | Add an item, or set its quantity when `override=True` |
| POST | `/cart/remove/<product_slug>/` | `product-remove` | – | Remove an item |
| POST | `/coupons/apply/` | `coupon-apply` | – | Apply a code. An empty or invalid code clears the current coupon. |
| POST | `/coupons/remove/` | `coupon-remove` | – | Remove the coupon (currently broken, see [business.md › Known gaps](business.md#known-gaps)) |
| GET, POST | `/orders/create/` | `order-create` | – | Checkout form; creates the order |
| GET | `/orders/payment/<order_id>/` | `order-payment` | – | PayPal payment page |
| GET | `/orders/success/<order_id>/` | `success-payment` | – | Marks the order as paid and empties the cart |
| – | `/admin/` | – | Staff | Django admin |
| – | `/silk/` | – | – | Silk request profiler (development) |

> `<order_id>` in the `/orders/…` URLs is the order's integer **primary key**, not the 16-character order reference.

### Error mapping

| Situation | What the user gets | Where |
| --- | --- | --- |
| Unknown product, category or order | `404` (`get_object_or_404`) | inventory, cart and orders views |
| Adding or removing an out-of-stock product | `404` (the lookup filters on `quantity > 0`) | [cart/views.py](cart/views.py) |
| Invalid add-to-cart form | Silently ignored, redirect to the cart | `product_add` |
| Checkout with an empty cart | Plain-text `200` response: `No items within the cart!` | `order_create` |
| Invalid checkout form | The form is re-rendered with errors | `order_create` |
| Wrong email or password | Redirect to login with an error message | `login_view` |
| Login on an inactive account | Redirect to login with an info message | `login_view` |
| Activation email cannot be sent | The new account is deleted and a `ValueError` is raised (`500`) | `register` |
| Invalid or expired activation token | Redirect to the register page | `activate_registered_account` |
| GET on a POST-only coupon view | `405 Method Not Allowed` (`@require_POST`) | [coupons/views.py](coupons/views.py) |
| Redis, RabbitMQ or PostgreSQL down | `500`, see [Troubleshooting](#troubleshooting) | – |

## Run the service

### Prerequisites

| Requirement | Version | Used for |
| --- | --- | --- |
| Python | 3.12 or newer (developed on 3.13) | Runtime |
| PostgreSQL | 14 or newer | Database and full-text search |
| Redis | Any recent version | Page and query cache. Catalog pages need it. |
| RabbitMQ | 3.13 | Celery broker. Placing an order needs it. |
| Docker (optional) | Any recent version | Quickest way to run the three services above |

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

The RabbitMQ management UI is then at <http://localhost:15672> (login `guest` / `guest`).

### 3. Configure

Review `e_commerce/settings.py` (every setting is listed in the [configuration reference](#configuration-reference)):

- **Database**: set `PASSWORD` in `DATABASES` to your PostgreSQL password (`change-me` with the Docker command above). The project expects database `e_commerce_project` on `localhost:5432`, user `postgres`.
- **Email**: use your own SMTP credentials, or print emails to the terminal while developing:

  ```python
  EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
  ```

- **PayPal**: in `templates/orders/order_payment.html`, set `client-id` in the PayPal SDK `<script>` URL to your own sandbox client ID (*Apps & Credentials* in the [PayPal Developer Dashboard](https://developer.paypal.com/dashboard/)), and pay with a sandbox buyer account.

### 4. Initialize the database

```bash
python manage.py migrate
python manage.py createsuperuser    # asks for an email address (the login) and a password
```

### 5. Run

Two terminals, both with the virtual environment activated:

```bash
# Terminal 1: web server
python manage.py runserver
```

```bash
# Terminal 2: Celery worker (sends order confirmation emails)
celery -A e_commerce worker --loglevel=info --pool=solo
```

`--pool=solo` is required on Windows, where Celery's default prefork pool is unsupported. Checkout still completes without a worker as long as RabbitMQ is up; the email waits in the queue.

### 6. Add some products

Sign in at <http://127.0.0.1:8000/admin/> with your superuser, then add:

1. **Inventory → Categories**: the slug is generated for you.
2. **Inventory → Products**: name, price (up to 9999.99), stock (0 to 100), description, image and category.
3. **Coupons → Codes** (optional): code (up to 10 characters), validity window, discount 0–100 (percent), *active*.

Then browse <http://127.0.0.1:8000/inventory/product-list/>.

> **Heads up:** catalog pages are cached for up to 30 minutes, so changes made in the admin take a while to show. Flush the cache to see them immediately:
>
> ```bash
> python manage.py shell -c "from django.core.cache import cache; cache.clear()"
> ```

### Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Product pages fail with a Redis connection error | Redis is not reachable at `127.0.0.1:6379`. Start it (step 2). |
| Placing an order fails with a kombu / Celery `OperationalError` | RabbitMQ is not running. The task is published when the order is created. |
| PostgreSQL `OperationalError` (connection refused, authentication failed) | PostgreSQL is down, or `DATABASES` credentials do not match. |
| New products do not appear in the store | Page cache. Flush it with the command in step 6. |
| Celery worker does not start on Windows | Use `--pool=solo`. |
| Activation or confirmation emails never arrive | Check SMTP credentials, or switch to the console backend. Order emails print in the Celery worker's terminal. |

## Configuration reference

All settings live in `e_commerce/settings.py` unless stated otherwise.

| Area | Setting | Default in this repository | Notes |
| --- | --- | --- | --- |
| Secret key | `SECRET_KEY` | A development key | Generate a new one for any shared environment. |
| Database | `DATABASES` | PostgreSQL `e_commerce_project` on `localhost:5432`, user `postgres` | PostgreSQL is required: search uses `django.contrib.postgres`. |
| Cache | `CACHES` | `redis://127.0.0.1:6379/1` | Redis must be reachable. |
| Celery broker | `CELERY_BROKER_URL` (not set) | Celery default: `amqp://guest:guest@localhost:5672//` | The Celery app reads settings with the `CELERY_` prefix. |
| Email | `EMAIL_BACKEND`, `EMAIL_HOST*`, `EMAIL_PORT`, `DEFAULT_FROM_EMAIL` | SMTP relay (Brevo) | Use your own credentials, or the console backend. |
| PayPal | `client-id` in `templates/orders/order_payment.html` | The author's client ID | Use your own sandbox ID. Currency is USD. |
| Guest cart | `CART_SESSION_ID` | `"cart"` | Session key holding guest carts. |
| Media | `MEDIA_URL`, `MEDIA_ROOT` | `/media/` served from `media/` (git-ignored) | Product images → `media/product/images/`, profile pictures → `media/profile_picture/images/`. |
| Debugging | `DEBUG`, `INTERNAL_IPS` | `True`, `127.0.0.1` | The Debug Toolbar only shows for internal IPs while `DEBUG` is on. |

Before deploying anywhere public, follow the checklist in [architecture.md › Deployment notes](architecture.md#deployment-notes).

## Roadmap

- [ ] Customer accounts: address book and order history. Link `Order` to `Account`.
- [ ] Let customers cancel an order.
- [ ] Verify PayPal payments on the server (Orders API or webhooks) and restrict order pages to their owner.
- [ ] Decrement stock when an order is paid.
- [ ] Automated tests and continuous integration (see [testing.md](testing.md)).
- [ ] Environment-based configuration with a `.env.example`.
- [ ] Docker Compose for the web app, Celery worker, PostgreSQL, Redis and RabbitMQ.
- [ ] Pagination on product lists, and content pages for the About, Why Us and Testimonial navbar links.
