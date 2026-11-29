# Testing

How to verify changes: what exists today, how to run Django's test runner against this stack, how to isolate Redis, Celery and email, and what to test first.

← Back to the [knowledge base index](README.md)

- [Current state](#current-state)
- [Running tests](#running-tests)
- [Isolating external services](#isolating-external-services)
- [Writing tests](#writing-tests)
  - [Example: guest cart](#example-guest-cart)
  - [Example: pricing](#example-pricing)
  - [Example: checkout](#example-checkout)
- [What to test first](#what-to-test-first)
- [Manual smoke test](#manual-smoke-test)

## Current state

- Each app has a `tests.py` placeholder; **there are no automated tests yet**.
- There is no CI pipeline, coverage setup or linter configuration.
- Adding tests and CI is on the [roadmap](products.md#roadmap).

## Running tests

The project uses Django's built-in test runner (`unittest`). No extra packages are needed.

```bash
python manage.py test                 # all apps
python manage.py test cart            # one app
python manage.py test cart.tests.GuestCartTests.test_add_stores_line_in_session
python manage.py test --keepdb        # reuse the test database between runs (faster)
```

Requirements:

- **PostgreSQL must be running.** The runner creates a `test_e_commerce_project` database, so the configured user needs the `CREATEDB` privilege (the default `postgres` user has it). SQLite will not work because search uses `django.contrib.postgres`.
- Redis and RabbitMQ are **not** needed if tests isolate them as shown below.

## Isolating external services

| Service | In tests | How |
| --- | --- | --- |
| Email | Captured in memory automatically | The test runner swaps in the `locmem` backend; inspect `django.core.mail.outbox` |
| Redis cache | Replace with local memory | `@override_settings(CACHES=LOCMEM_CACHE)` on the test class |
| Celery / RabbitMQ | Patch the task call | `mock.patch("orders.views.order_created.delay")` |
| PayPal | Not called by the server | Test the success URL directly |

Put the shared override in one place, for example a `test_utils.py` at the project root:

```python
LOCMEM_CACHE = {
    "default": {"BACKEND": "django.core.cache.backends.locmem.LocMemCache"}
}
```

Clear the cache between tests that hit cached views (`cache.clear()` in `setUp`), because cached pages and querysets otherwise leak between tests.

## Writing tests

- Put tests in the app's `tests.py`; when it grows, switch to a `tests/` package (`tests/__init__.py`, `tests/test_cart.py`, …).
- Use `setUpTestData` for objects shared by a class, and `self.client` for anything that goes through URLs, sessions or login.
- Reverse URLs by name (`reverse("product-add", args=[slug])`), never hard-code paths.
- Product creation needs an image path; a string such as `"product/images/test.jpg"` is enough when the file is not opened.

### Example: guest cart

```python
# cart/tests.py
from decimal import Decimal

from django.test import TestCase, override_settings
from django.urls import reverse

from inventory.models import Category, Product

LOCMEM_CACHE = {"default": {"BACKEND": "django.core.cache.backends.locmem.LocMemCache"}}


@override_settings(CACHES=LOCMEM_CACHE)
class StoreTestCase(TestCase):
    """Shared fixture: one category and one in-stock product."""

    @classmethod
    def setUpTestData(cls):
        category = Category.objects.create(name="Shoes")
        cls.product = Product.objects.create(
            name="Runner", price=Decimal("50.00"), quantity=5,
            description="Light running shoe", image="product/images/runner.jpg",
            category=category,
        )


class GuestCartTests(StoreTestCase):
    def test_add_stores_line_in_session(self):
        url = reverse("product-add", args=[self.product.slug])
        response = self.client.post(url, {"quantity": 2})

        self.assertRedirects(response, reverse("cart-detail"), fetch_redirect_response=False)
        line = self.client.session["cart"][str(self.product.id)]
        self.assertEqual(line["quantity"], 2)
        self.assertEqual(line["price"], "50.00")

    def test_out_of_stock_product_cannot_be_added(self):
        self.product.quantity = 0
        self.product.save()

        response = self.client.post(reverse("product-add", args=[self.product.slug]), {"quantity": 1})

        self.assertEqual(response.status_code, 404)
```

### Example: pricing

```python
from django.contrib.auth.models import AnonymousUser
from django.contrib.sessions.backends.db import SessionStore
from django.test import RequestFactory

from cart.cart import Cart


def make_guest_cart():
    request = RequestFactory().get("/")
    request.user = AnonymousUser()
    request.session = SessionStore()
    return Cart(request)


class PricingTests(StoreTestCase):
    def test_sub_total_adds_flat_tax(self):
        cart = make_guest_cart()
        cart.add(self.product, quantity=2)   # 2 × 50

        self.assertEqual(cart.get_total_price(), Decimal("100.00"))
        self.assertEqual(cart.get_sub_total(), Decimal("120.00"))
```

### Example: checkout

```python
from unittest import mock

from orders.models import Order


class CheckoutTests(StoreTestCase):
    @mock.patch("orders.views.order_created.delay")
    def test_checkout_creates_unpaid_order_and_queues_email(self, delay):
        self.client.post(reverse("product-add", args=[self.product.slug]), {"quantity": 1})

        response = self.client.post(reverse("order-create"), {
            "email": "buyer@example.com", "first_name": "Test", "last_name": "Buyer",
            "state_governorates": "Cairo", "city": "Cairo", "street": "1 Main St",
            "postal_code": "11511",
        })

        order = Order.objects.get()
        self.assertFalse(order.paid)
        self.assertEqual(order.order_items.count(), 1)
        delay.assert_called_once_with(order.id)
        self.assertRedirects(response, reverse("order-payment", args=[order.id]),
                             fetch_redirect_response=False)
```

## What to test first

Ordered by risk. Rules referenced here are defined in [business.md](business.md).

1. **Cart math**: totals, discount rounding, flat tax, empty cart (`cart/cart.py`).
2. **Coupons**: case-insensitive match, validity window, inactive codes, empty code clears, coupon cleared when the cart empties.
3. **Login merge**: quantities summed, missing products skipped, guest coupon dropped.
4. **Checkout**: empty-cart response, order lines copy prices, email task queued, cart kept until payment.
5. **Payment success**: marks paid once, clears the cart, idempotent on reload.
6. **Accounts**: inactive until activation, invalid token redirects, activation email sent (`mail.outbox`).
7. **Search**: ranking and exclusion of out-of-stock products (needs PostgreSQL, which the test DB already is).
8. **Regression tests for [known gaps](business.md#known-gaps)** as they get fixed.

## Manual smoke test

Run before merging anything that touches checkout. Services from [products.md › Run the service](products.md#run-the-service) must be up, with the console email backend.

- [ ] `python manage.py check` and `python manage.py makemigrations --check --dry-run` are clean.
- [ ] Product list, a category page, a product page and a search load.
- [ ] As a guest: add two products, change a quantity, remove one, apply and clear a coupon. Totals match the [pricing formula](business.md#pricing).
- [ ] Log in: the guest cart merges into the account cart.
- [ ] Checkout: the order appears in the admin as unpaid and the Celery worker prints the confirmation email.
- [ ] Pay with a PayPal sandbox buyer: the order becomes paid and the cart is empty.
- [ ] Register a new account: the activation link printed in the terminal activates it.
