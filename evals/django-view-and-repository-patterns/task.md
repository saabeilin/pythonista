# Inventory Booking API

## Problem/Feature Description

A warehouse management startup is building a simple HTTP API to allow their warehouse floor app to book inventory items for outgoing orders. When a picker selects items from a shelf, the app sends a booking request that reserves the quantity and records which picker made the request.

The engineering team is starting a fresh Django project and needs the initial implementation of two endpoints: one to create a booking, and one to list all open bookings for a given SKU. The domain is straightforward: a `Booking` has a SKU, quantity, picker ID, and status (open/fulfilled/cancelled). Multiple bookings can exist for the same SKU.

The team wants clean architecture — business logic separate from HTTP handling, and the database layer kept away from the rest of the application. The API must not depend on Django REST Framework, since the team prefers to keep the dependency footprint minimal.

## Output Specification

Produce a Django application with the following endpoints:

- `POST /bookings/` — Create a new booking. Body: `{"sku": "WIDGET-A", "quantity": 3, "picker_id": 42}`. Returns 201 with `{"id": ..., "status": "open"}`.
- `GET /bookings/?sku=WIDGET-A` — List all open bookings for a SKU. Returns 200 with a JSON array.

Structure the project as:

```
warehouse/
├── manage.py
├── pyproject.toml
├── warehouse/
│   └── settings.py
└── bookings/
    ├── domain/
    │   ├── models.py
    │   ├── ports.py
    │   └── services.py
    ├── infrastructure/
    │   └── db/
    │       ├── models.py
    │       └── repositories.py
    ├── views/
    │   └── bookings.py
    └── urls.py
```

Include Django migrations for the ORM model. Use SQLite for the database.

Write the implementation so it is runnable (`python manage.py migrate && python manage.py runserver`).
