# Shipment Dispatch Module

## Problem/Feature Description

A logistics platform needs a shipment dispatch module. When a warehouse operator dispatches a shipment, the system must:

1. Load the shipment and confirm it is in `ready` state.
2. Reserve a slot with an external carrier, which is an HTTP API that returns a tracking number.
3. Stamp the shipment with the tracking number and a dispatch timestamp, and persist it.
4. Publish a `ShipmentDispatched` event to a message bus so downstream billing can react.

A shipment is only eligible for dispatch if its total weight is at or below the carrier's declared limit, and if it has at least one parcel. Both of those are business rules with no I/O.

The carrier API is flaky and slow, so the team must be able to run the entire dispatch test suite with no network access and no database. Dispatch timestamps appear in assertions, so tests must be able to control the current time.

## Output Specification

Implement a self-contained Python package with this structure:

```
dispatch/
├── pyproject.toml
└── src/
    └── dispatch/
        ├── __init__.py
        ├── models.py
        ├── ports.py
        ├── rules.py
        ├── services.py
        ├── errors.py
        └── infrastructure/
            ├── __init__.py
            ├── composition.py
            ├── config.py
            ├── db/
            │   └── repositories.py
            └── http/
                └── carrier.py
```

Plus a test layout:

```
tests/
├── fakes/
│   └── __init__.py       # in-memory / stub implementations of every port
└── test_dispatch.py
```

Requirements:

- `DispatchService.dispatch(shipment_id)` orchestrates the flow above.
- Every outbound dependency is a port. Include the clock.
- `infrastructure/composition.py` exposes a single builder function that constructs the concrete adapters from settings and returns the wired service.
- `infrastructure/http/carrier.py` must translate carrier HTTP failures into a domain error before they leave the adapter.
- `tests/fakes/` provides an in-memory repository, a stub carrier, a recording event publisher, and a frozen clock.
- `tests/test_dispatch.py` contains at least four tests: a successful dispatch asserted through the fakes' observable state, a shipment in the wrong state, an overweight shipment, and a carrier failure surfacing as a domain error. No `unittest.mock`, no network, no database.
