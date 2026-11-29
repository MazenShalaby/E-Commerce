# Business rules

The rules the store enforces: what can be bought, how carts and coupons behave, how money is calculated and how an order moves from created to paid. Each rule points to the code that implements it.

← Back to the [knowledge base index](README.md)

- [Catalog and stock](#catalog-and-stock)
- [Accounts](#accounts)
- [Cart](#cart)
  - [Guest to customer merge](#guest-to-customer-merge)
- [Coupons](#coupons)
- [Pricing](#pricing)
  - [Worked example](#worked-example)
- [Order lifecycle](#order-lifecycle)
- [Payments](#payments)
- [Notifications](#notifications)
- [Known gaps](#known-gaps)

## Catalog and stock

| Rule | Implemented in |
| --- | --- |
| A category or product gets a slug from its name on first save if none is set. Category slugs are unique; product slugs are not enforced unique. | `save()` in [inventory/models.py](inventory/models.py) |
| Price is a decimal with 2 places, at most `9999.99`. | `Product.price` (`max_digits=6`) |
| Stock (`Product.quantity`) is an integer from `0` to `100`. | `Product.quantity` validators |
| Out-of-stock products are **shown** in product lists and detail pages. | [inventory/views.py](inventory/views.py) |
| Out-of-stock products are **hidden** from search results. | `product_search` filters `quantity__gt=0` |
| Out-of-stock products **cannot be added** to a cart. | `product_add` looks up with `quantity__gt=0` |
| Stock is **not** decremented when an order is placed or paid. | – (see [Known gaps](#known-gaps)) |
| Newest products are listed first. | `Product.Meta.ordering = ['-created_at']` |

## Accounts

- Users sign in with **email + password**; there is no username.
- Registration creates the account **inactive** and emails a one-time activation link (`default_token_generator`). Inactive accounts cannot sign in and are told to activate first.
- If the activation email fails to send, the account is deleted so the user can register again.
- Signed-in users visiting `/accounts/register/` or `/accounts/login/` are redirected home.

Code: [accounts/views.py](accounts/views.py), [accounts/models.py](accounts/models.py).

## Cart

The cart has one API ([cart/cart.py](cart/cart.py)) and two storages, picked per request:

| | Guest | Signed-in customer |
| --- | --- | --- |
| Storage | Session, key `CART_SESSION_ID` (`"cart"`) | `Cart` + `CartItem` rows, one cart per account |
| Unit price used | Price **when the item was first added** (stored as a string in the session) | **Current** product price, read live |
| Coupon stored in | Session key `coupon_id` | `Cart.coupon` foreign key |
| One line per product | Dictionary keyed by product id | `UniqueConstraint(cart, product)` |

Rules:

- **Add** (`POST /cart/add/<slug>/`): quantity is chosen from 1–10. By default the quantity is **added** to the existing line; with `override=True` (the quantity selector on the cart page) it **replaces** it. There is no cap against available stock.
- **Remove** deletes the whole line.
- **Coupon reset**: whenever the cart becomes empty (on remove, clear, or when the cart page is opened), the coupon is cleared.
- **Item count** in the navbar is the sum of quantities, not the number of lines.

### Guest to customer merge

On every successful login, the `user_logged_in` signal ([cart/signals.py](cart/signals.py)) calls `Cart.merge_session_cart()`:

1. Each session line is added to the customer's database cart. If the product is already there, **quantities are summed**.
2. Products that no longer exist are skipped.
3. The session cart is emptied and the **guest coupon is dropped**. A coupon already on the customer cart is kept.

## Coupons

| Rule | Implemented in |
| --- | --- |
| A coupon is a whole-number **percentage** from 0 to 100. | `Coupon.discount` validators |
| Codes are unique, up to 10 characters, matched **case-insensitively**. | `coupon_apply` (`code__iexact`) |
| A code applies only if `active` is true and now is within `valid_from` ≤ now ≤ `valid_to`. | `coupon_apply` |
| Submitting an empty or invalid code **clears** the current coupon. This is also how the *Remove Coupon* button works today. | `coupon_apply` → `cart.clear_coupon()` |
| One coupon per cart. Applying a new one replaces the old one. | `Cart.set_coupon()` |
| Validity is checked **only when the code is applied**, not again at checkout or payment. | – |
| There is no usage limit per coupon or per customer. | – |

## Pricing

All amounts are computed on the server by the cart helper and rendered into the cart and payment pages.

```text
items_total      = Σ unit_price × quantity
discounted_total = round(items_total × (1 − discount% / 100), 2)      # = items_total when no coupon
discount_value   = items_total − discounted_total
sub_total        = discounted_total + 20                               # flat tax, in USD
```

| Method | Returns |
| --- | --- |
| `get_total_price()` | `items_total` |
| `get_total_after_discount()` | `discounted_total` |
| `get_discounted_value()` | `discount_value` |
| `get_sub_total(tax_value=20)` | `sub_total`, the amount charged by PayPal |

- The **tax is a flat $20 per order**, not a percentage, and it is not discounted.
- The cart page shows `0` instead of `$20` while the cart is empty.
- Currency is **USD** everywhere (PayPal SDK `currency=USD`).

### Worked example

Two items at $50 and one at $30, with a 10% coupon:

| Step | Value |
| --- | --- |
| Items total | 2 × 50 + 1 × 30 = **$130.00** |
| Discount (10%) | **−$13.00** |
| After discount | **$117.00** |
| Flat tax | **+$20.00** |
| Sub total (charged) | **$137.00** |

## Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created: POST /orders/create/ (valid form, non-empty cart)
    Created --> Paid: GET /orders/success/<id>/ after PayPal capture
    Paid --> [*]
```

1. **Created**: `order_create` saves an `Order` (`paid=False`) from the checkout form and one `OrderItem` per cart line, copying each line's unit price. It then queues the `order_created` email task and redirects to the payment page. The cart is **not** emptied yet.
2. **Payment page**: shows the current cart and passes `cart.get_sub_total()` to PayPal.
3. **Paid**: after PayPal captures the payment in the browser, the shopper is redirected to `/orders/success/<id>/`, which sets `paid=True` and empties the cart. Revisiting the page does nothing more.

What an order stores, and what it does not:

- Stored: shipping details (email, names, governorate, city, street, postal code), lines with unit price and quantity, `paid`, timestamps.
- **Not stored**: the coupon, the discount, the tax, the amount actually charged, the PayPal transaction id, or the customer account.
- `Order.get_total_cost()` returns the **items total only** (no discount, no tax), so it differs from what PayPal charged whenever a coupon or tax applies.

Shipping addresses are limited to **Egypt's 27 governorates** (`Order.EgyptGovernorates`).

## Payments

- PayPal Checkout runs entirely in the browser via the JavaScript SDK (`createOrder` / `onApprove` → `actions.order.capture()`).
- The server never talks to PayPal; it trusts the redirect to the success URL.
- There is no refund, cancellation or partial-payment flow.

## Notifications

| Event | Email | Sent by |
| --- | --- | --- |
| Account registered | Activation link (`templates/accounts/account_activation_mail.html`) | Synchronously, in the `register` view |
| Order created | "Order Placement" with the order reference | Celery task `orders.tasks.order_created` |

No email is sent when an order is paid.

## Known gaps

Issues found while documenting. They are business risks, not just code smells; fix them before taking real money.

| Gap | Impact | Where |
| --- | --- | --- |
| Payment is never verified server-side; anyone can open `/orders/success/<id>/`. | Orders can be marked paid without paying. | `success_payment` |
| Order URLs use sequential integer ids with no owner check. | Anyone can view other customers' orders by changing the number. | [orders/urls.py](orders/urls.py) |
| The amount charged is read from the cart at payment time, not from the order. | Editing the cart after checkout changes what is charged for an existing order. | `order_payment.html` |
| Stock is never decremented, and add-to-cart is not capped by stock. | Overselling. | – |
| A product that goes out of stock cannot be removed from a cart (`404`). | Customers get stuck with the item. | `product_remove` |
| `coupon_remove` calls `cart.remove_coupon()`, which does not exist (the method is `clear_coupon()`). | `POST /coupons/remove/` raises `AttributeError`. The button in the cart page posts to `coupon-apply` instead, so users do not hit it today. | [coupons/views.py](coupons/views.py) |
| Coupon validity is not re-checked at checkout. | An expired or deactivated coupon still discounts a cart that applied it earlier. | `Cart.coupon` |
| Deleting a product deletes its order lines (`on_delete=CASCADE`). | Order history is silently rewritten. | `OrderItem.product` |
| Orders are not linked to accounts. | No order history per customer. | `Order` |
