# Conventions

How code, templates, dependencies and commits are written in this project. Follow the existing patterns unless a change here says otherwise.

← Back to the [knowledge base index](README.md)

- [Dependencies](#dependencies)
- [Project layout](#project-layout)
- [Naming](#naming)
- [Models](#models)
- [Views](#views)
- [Forms and templates](#forms-and-templates)
- [Settings and secrets](#settings-and-secrets)
- [Git workflow](#git-workflow)
- [Pull requests](#pull-requests)

## Dependencies

- All runtime dependencies are **pinned** to exact versions in [requirements.txt](requirements.txt).
- Add a dependency with `pip install <package>==<version>`, then add the same pinned line to `requirements.txt` (keep it alphabetical). Do not dump a full `pip freeze` from a dirty environment.
- Development-only tools (Debug Toolbar, Silk) are currently in the same file and wired into `INSTALLED_APPS` unconditionally.
- Both `psycopg` (v3, the one Django uses) and `psycopg2-binary` are listed; new code should not depend on `psycopg2`.

| Package | Role |
| --- | --- |
| `Django` | Framework |
| `psycopg` | PostgreSQL driver |
| `django-redis`, `redis` | Cache backend |
| `celery` | Background tasks |
| `django-crispy-forms`, `crispy-bootstrap4` | Form rendering |
| `pillow` | `ImageField` |
| `django-debug-toolbar`, `django-silk` | Development diagnostics |

## Project layout

- **One app per domain**: `accounts`, `inventory`, `cart`, `coupons`, `orders`. New features go into the app that owns the data; create a new app only for a new domain.
- Standard module names per app: `models.py`, `views.py`, `urls.py`, `forms.py`, `admin.py`, `tests.py`. Optional ones keep these names:
  - `context_processors.py` for template-wide context
  - `signals.py` for receivers, imported in the app's `AppConfig.ready()`
  - `tasks.py` for Celery tasks (`@shared_task`), autodiscovered
- Register apps with their config class: `'cart.apps.CartConfig'`.
- Business logic that spans storage types lives in a helper class (see `cart/cart.py`), not in views or templates.

## Naming

| Thing | Convention | Example |
| --- | --- | --- |
| URL path segments | kebab-case | `product-list/`, `product-detail/<slug>/` |
| URL names | kebab-case, `<noun>-<action>` | `product-add`, `cart-detail`, `order-create`, `coupon-apply` |
| URL kwargs | `<model>_slug`, `<model>_id` | `product_slug`, `order_id` |
| View functions | snake_case, `<noun>_<action>` | `product_list`, `order_create`, `coupon_apply` |
| Views clashing with Django names | `_view` suffix | `login_view`, `logout_view` |
| Forms | `<Model><Action>Form` | `CartAddForm`, `OrderCreateForm`, `CouponApplyForm` |
| Templates | `templates/<app>/<model>_<action>.html` | `orders/order_create.html`, `cart/cart_detail.html` |
| Template partials | `templates/parts/` | `parts/navbar.html` |
| Cache keys | `<noun>_<qualifier>` | `products_all`, `product_<slug>`, `search_<query>` |
| Model choices | Inner `TextChoices` class | `Account.Gender`, `Order.EgyptGovernorates` |

## Models

- Every model defines `__str__`.
- Add a `Meta` with `verbose_name`, `verbose_name_plural`, `ordering` and `indexes` for columns you filter or sort on.
- Timestamps: `created_at = DateTimeField(auto_now_add=True)`, `updated_at = DateTimeField(auto_now=True)`.
- Slugs are generated in `save()` with `slugify(self.name)` when empty, and are read-only in the admin.
- Validate ranges with `MinValueValidator` / `MaxValueValidator` on the field.
- Set `related_name` on foreign keys that are traversed in reverse (`items`, `order_items`, `category_products`).
- Every model gets an `admin.py` registration with `list_display`, `search_fields` and `list_filter`.

See [database.md](database.md) for the resulting schema.

## Views

- **Function-based views** throughout.
- Fetch single objects with `get_object_or_404`.
- **Redirect after a successful POST** (`redirect("cart-detail")`); never render a page directly from a successful POST.
- Restrict POST-only actions with `@require_POST`.
- Access the cart only through `Cart(request)`; never read `request.session["cart"]` directly.
- Use `select_related` / `prefetch_related` for relations shown in templates.
- Report user-facing outcomes with `django.contrib.messages` (`success`, `info`, `error`); they render in `parts/alerts.html`.
- Side effects that talk to external services (email) go to a Celery task called with `.delay()` and receive **ids**, not model instances.
- Keep the context dictionary in a variable named `context`.

## Forms and templates

- Templates extend `base.html` and fill `{% block title %}` and `{% block content %}`.
- Render forms with crispy (`{% load crispy_forms_tags %}`, `{{ form|crispy }}`); every POST form includes `{% csrf_token %}`.
- Always build links with `{% url 'name' … %}`, never hard-coded paths.
- Static assets go under `static/` and are referenced with `{% static %}`.
- Do not compute money in templates; call cart helper methods (`cart.get_sub_total`).

## Settings and secrets

- There is one `e_commerce/settings.py`, divided into sections with banner comments:

  ```python
  ########################### [Cache Configuration] ##########################
  ```

  Put new settings in a matching section, or add a new banner.
- Mark settings added for a third-party or local feature with a short trailing comment (`# new`, `# silk`).
- **Never commit real credentials.** New secrets must be read from environment variables (`os.environ["…"]`). Existing hard-coded values are development placeholders and are scheduled to move (see [products.md › Roadmap](products.md#roadmap)).

## Git workflow

- `develop` is the default and integration branch. Branch from it: `feat/<topic>`, `fix/<topic>`, `docs/<topic>`, `refactor/<topic>`.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/), scoped by app when it applies:

  ```text
  feat(cart): add quantity selector on cart page
  fix(accounts): fix register view function
  refactor(orders): remove Payment model and related payment logic
  style(cart): rename coupon remove to a suitable name
  chore: install and configure Django Silk
  docs: split README into a knowledge base
  ```

  Types used in the history: `feat`, `fix`, `refactor`, `style`, `chore`, `docs`.
- Keep a model change and its migration in the same commit.
- Lowercase, imperative subject, no trailing period.

## Pull requests

1. Open the PR against `develop`, explaining what changed and why.
2. `python manage.py check` passes and `python manage.py makemigrations --check --dry-run` reports no missing migrations.
3. Tests pass (see [testing.md](testing.md)); new behavior comes with a test.
4. If you change a rule, route, model or convention, update the matching page in this knowledge base in the same PR.
