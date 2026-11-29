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

</div>

---

A server-rendered Django 6 store split into five apps (`accounts`, `inventory`, `cart`, `coupons`, `orders`), backed by PostgreSQL, Redis and RabbitMQ/Celery. `develop` is the default branch.

This README is the **index of the project's knowledge base**. Each topic lives in its own file; open the one you need.

## Knowledge base

### [products.md](products.md)

What the store does and how to run it.

- [Overview](products.md#overview)
- [Features](products.md#features)
- [Domain concepts](products.md#domain-concepts)
- [HTTP API](products.md#http-api)
  - [Error mapping](products.md#error-mapping)
- [Run the service](products.md#run-the-service)
  - [Troubleshooting](products.md#troubleshooting)
- [Configuration reference](products.md#configuration-reference)
- [Roadmap](products.md#roadmap)

### [business.md](business.md)

The rules the store enforces, and where they are implemented.

- [Catalog and stock](business.md#catalog-and-stock)
- [Accounts](business.md#accounts)
- [Cart](business.md#cart)
  - [Guest to customer merge](business.md#guest-to-customer-merge)
- [Coupons](business.md#coupons)
- [Pricing](business.md#pricing)
  - [Worked example](business.md#worked-example)
- [Order lifecycle](business.md#order-lifecycle)
- [Payments](business.md#payments)
- [Notifications](business.md#notifications)
- [Known gaps](business.md#known-gaps)

### [architecture.md](architecture.md)

How the code is organized and how the pieces run together.

- [File structure](architecture.md#file-structure)
- [Where to look](architecture.md#where-to-look)
- [High-level architecture](architecture.md#high-level-architecture)
- [Startup sequence](architecture.md#startup-sequence)
- [Layers](architecture.md#layers)
  - [Apps](architecture.md#apps)
  - [The cart helper](architecture.md#the-cart-helper)
  - [Cross-cutting hooks](architecture.md#cross-cutting-hooks)
- [Purchase flow](architecture.md#purchase-flow)
- [Caching](architecture.md#caching)
- [Background jobs](architecture.md#background-jobs)
- [Front end](architecture.md#front-end)
- [Development tooling](architecture.md#development-tooling)
- [Deployment notes](architecture.md#deployment-notes)

### [database.md](database.md)

Schema, relationships and migrations.

- [Engine and connection](database.md#engine-and-connection)
- [Entity relationship diagram](database.md#entity-relationship-diagram)
- [Tables](database.md#tables)
- [Relationships and delete behavior](database.md#relationships-and-delete-behavior)
- [Data outside PostgreSQL](database.md#data-outside-postgresql)
- [Migrations](database.md#migrations)
- [Gotchas](database.md#gotchas)

### [conventions.md](conventions.md)

How code, templates, dependencies and commits are written.

- [Dependencies](conventions.md#dependencies)
- [Project layout](conventions.md#project-layout)
- [Naming](conventions.md#naming)
- [Models](conventions.md#models)
- [Views](conventions.md#views)
- [Forms and templates](conventions.md#forms-and-templates)
- [Settings and secrets](conventions.md#settings-and-secrets)
- [Git workflow](conventions.md#git-workflow)
- [Pull requests](conventions.md#pull-requests)

### [testing.md](testing.md)

How to verify changes.

- [Current state](testing.md#current-state)
- [Running tests](testing.md#running-tests)
- [Isolating external services](testing.md#isolating-external-services)
- [Writing tests](testing.md#writing-tests)
- [What to test first](testing.md#what-to-test-first)
- [Manual smoke test](testing.md#manual-smoke-test)

## Quick start

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
celery -A e_commerce worker --loglevel=info --pool=solo   # second terminal
```

PostgreSQL, Redis and RabbitMQ must be running first. Full steps are in [products.md › Run the service](products.md#run-the-service).

## Contributing

Issues and pull requests against `develop` are welcome. Read [conventions.md](conventions.md) first, and update the matching knowledge-base page whenever you change a rule, route, model or convention.

## Author

**Mazen Shalaby**, [@MazenShalaby](https://github.com/MazenShalaby)
