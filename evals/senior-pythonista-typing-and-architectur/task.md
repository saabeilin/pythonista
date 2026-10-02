# Coupon Validation Service

## Problem/Feature Description

An e-commerce platform needs a coupon validation module. Before checkout, the platform checks whether a coupon code is valid for a given customer and cart total. The rules are: a coupon has a minimum spend threshold, an optional expiry date, and a maximum number of redemptions. A coupon can also be restricted to specific customer tiers (e.g. `premium`, `standard`).

The module needs to handle several clearly distinct failure modes: coupon not found, coupon expired, spend threshold not met, redemption limit reached, and wrong customer tier. These failures are expected business outcomes — not programmer errors — and callers need to know which failure occurred so they can show the user a helpful message.

The module also needs configuration for the external coupon database URL and an API key. Engineers will run this in two environments: a service environment (reading from real env vars) and a test environment (passing values directly).

## Output Specification

Implement a self-contained Python module with the following structure:

```
coupon-service/
├── pyproject.toml
└── src/
    └── coupons/
        ├── __init__.py
        ├── config.py          # Settings class
        ├── domain/
        │   ├── __init__.py
        │   ├── models.py      # Coupon, Cart, CustomerProfile domain models
        │   ├── ports.py       # CouponRepository protocol
        │   ├── rules.py       # Validation pure functions
        │   └── services.py    # CouponValidationService
        └── infrastructure/
            ├── __init__.py
            └── http_client.py  # Stub HTTP adapter for the coupon database
```

`CouponValidationService.validate(coupon_code, cart, customer)` should return a typed result indicating success or one of the named failure modes (not raise exceptions for expected failures). Use a `Result`-style type.

The `CouponRepository` port should be defined using the appropriate Python mechanism for structural subtyping.

Include a `pyproject.toml` with dependency declarations (pydantic, pydantic-settings) and ruff configuration.

Also write a `tests/test_rules.py` with at least three unit tests for the pure validation functions in `rules.py` to demonstrate how the module is tested.
