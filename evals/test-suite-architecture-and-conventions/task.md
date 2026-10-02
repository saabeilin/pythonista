# Subscription Service Test Suite

## Problem/Feature Description

A SaaS platform manages customer subscriptions with a simple lifecycle: a subscription can be created (status: `trial`), activated (status: `active`), suspended (status: `suspended`), and cancelled (status: `cancelled`). The domain service enforces that only certain transitions are valid — for example, a cancelled subscription cannot be reactivated.

The team has written the domain logic but has no tests yet. They need a complete test suite added to the project. The suite should cover both individual pieces of logic (the transition rules, the billing calculation) and full use-case flows (a subscription moving through its lifecycle). The team cares about test organisation and wants it to stay maintainable as the project grows.

## Input Files

The following source files define the domain. Extract them before beginning.

=============== FILE: src/subscriptions/__init__.py ===============

=============== FILE: src/subscriptions/domain/__init__.py ===============

=============== FILE: src/subscriptions/domain/models.py ===============
from __future__ import annotations
from pydantic import BaseModel, Field, ConfigDict


class Subscription(BaseModel):
    model_config = ConfigDict(frozen=True)

    id: int = Field(gt=0)
    customer_id: int = Field(gt=0)
    plan: str
    status: str = "trial"
    monthly_price_cents: int = Field(ge=0)


class BillingRecord(BaseModel):
    model_config = ConfigDict(frozen=True)

    subscription_id: int
    amount_cents: int
    description: str

=============== FILE: src/subscriptions/domain/ports.py ===============
from __future__ import annotations
from typing import Protocol
from collections.abc import Sequence
from subscriptions.domain.models import Subscription


class SubscriptionRepository(Protocol):
    def get(self, subscription_id: int) -> Subscription | None: ...
    def save(self, subscription: Subscription) -> Subscription: ...
    def list_by_status(self, status: str) -> Sequence[Subscription]: ...

=============== FILE: src/subscriptions/domain/rules.py ===============
from __future__ import annotations

VALID_TRANSITIONS: dict[str, set[str]] = {
    "trial": {"active", "cancelled"},
    "active": {"suspended", "cancelled"},
    "suspended": {"active", "cancelled"},
    "cancelled": set(),
}


def can_transition(current: str, target: str) -> bool:
    return target in VALID_TRANSITIONS.get(current, set())


def calculate_prorated_billing_cents(
    monthly_price_cents: int,
    days_in_period: int,
    total_days_in_month: int,
) -> int:
    if total_days_in_month == 0:
        return 0
    return round(monthly_price_cents * days_in_period / total_days_in_month)

=============== FILE: src/subscriptions/domain/services.py ===============
from __future__ import annotations
from subscriptions.domain.models import Subscription, BillingRecord
from subscriptions.domain.ports import SubscriptionRepository
from subscriptions.domain.rules import can_transition, calculate_prorated_billing_cents


class InvalidTransitionError(Exception):
    pass


class SubscriptionService:
    def __init__(self, repository: SubscriptionRepository) -> None:
        self._repository = repository

    def activate(self, subscription_id: int) -> Subscription:
        sub = self._repository.get(subscription_id)
        if sub is None:
            raise ValueError(f"Subscription {subscription_id} not found")
        if not can_transition(sub.status, "active"):
            raise InvalidTransitionError(
                f"Cannot activate subscription in status '{sub.status}'"
            )
        updated = sub.model_copy(update={"status": "active"})
        return self._repository.save(updated)

    def suspend(self, subscription_id: int) -> Subscription:
        sub = self._repository.get(subscription_id)
        if sub is None:
            raise ValueError(f"Subscription {subscription_id} not found")
        if not can_transition(sub.status, "suspended"):
            raise InvalidTransitionError(
                f"Cannot suspend subscription in status '{sub.status}'"
            )
        updated = sub.model_copy(update={"status": "suspended"})
        return self._repository.save(updated)

    def cancel(self, subscription_id: int) -> Subscription:
        sub = self._repository.get(subscription_id)
        if sub is None:
            raise ValueError(f"Subscription {subscription_id} not found")
        if not can_transition(sub.status, "cancelled"):
            raise InvalidTransitionError(
                f"Cannot cancel subscription in status '{sub.status}'"
            )
        updated = sub.model_copy(update={"status": "cancelled"})
        return self._repository.save(updated)

    def generate_prorated_bill(
        self,
        subscription_id: int,
        days_in_period: int,
        total_days_in_month: int,
    ) -> BillingRecord:
        sub = self._repository.get(subscription_id)
        if sub is None:
            raise ValueError(f"Subscription {subscription_id} not found")
        amount = calculate_prorated_billing_cents(
            sub.monthly_price_cents, days_in_period, total_days_in_month
        )
        return BillingRecord(
            subscription_id=subscription_id,
            amount_cents=amount,
            description=f"Prorated charge for {days_in_period} days",
        )

## Output Specification

Add a complete test suite to the project. The suite should cover:
- The transition rules in `rules.py` (all valid and some invalid transitions)
- The billing calculation in `rules.py`
- The `SubscriptionService` use cases via workflow-style tests covering the full lifecycle

Also add or update `pyproject.toml` with pytest and ruff configuration.

Final project layout should include:
```
tests/
├── conftest.py
├── fakes/
│   ├── __init__.py
│   └── repositories.py
├── unit/
│   └── subscriptions/
│       └── domain/
│           ├── test_rules.py
│           └── test_services.py   (optional — unit-level service tests)
└── workflow/
    └── test_subscription_lifecycle.py
pyproject.toml
```
