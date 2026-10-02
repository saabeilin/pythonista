# CSV Data Export Tool

## Problem/Feature Description

The data team at a logistics company needs a standalone command-line tool to export shipment records from a REST API into a local CSV file. The tool will be run by engineers on their laptops and in automated CI jobs. It needs to accept the target API's base URL and an optional date range filter, then page through the shipment records, writing them to disk.

The tool must behave correctly when interrupted (e.g. Ctrl-C during a long export run), report meaningful error messages without polluting piped output, and be installable via pip so team members can run it as a shell command.

The shipment API returns JSON in the following format when you GET `/shipments?from_date=YYYY-MM-DD&to_date=YYYY-MM-DD&page=N&size=100`:

```json
{
  "items": [
    {"id": "SHP-001", "origin": "LHR", "destination": "JFK", "weight_kg": 12.5, "status": "delivered", "date": "2024-01-15"},
    {"id": "SHP-002", "origin": "CDG", "destination": "ORD", "weight_kg": 8.0, "status": "in_transit", "date": "2024-01-15"}
  ],
  "total": 342,
  "page": 0,
  "size": 100
}
```

An empty `items` array signals the end of results.

## Output Specification

Produce a Python project with the following structure:

```
export-tool/
├── pyproject.toml
├── src/
│   └── export_tool/
│       ├── __init__.py
│       ├── tool.py        # CLI entry point and command definitions
│       ├── config.py      # Configuration / settings class
│       └── api.py         # HTTP client for fetching shipments
└── README.md
```

The CLI should be invocable as:
```
export-tool export --api-url https://api.example.com --output shipments.csv
export-tool export --api-url https://api.example.com --from-date 2024-01-01 --to-date 2024-01-31 --output january.csv
```

The exported CSV should have columns: `id`, `origin`, `destination`, `weight_kg`, `status`, `date`.

Write a `README.md` documenting how to install and run the tool.
