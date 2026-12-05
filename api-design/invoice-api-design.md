---
type: api-design
state: built
status: draft
owner: "Anchal Sinha"
covers: []
requirements: []
---

# Invoice API design

## Purpose

`invoice-service` is a Flask service that provides an HTTP API to list, create, and send invoices (source: `README.md`, `app.py`). It stores invoices in memory in `INVOICES` (source: `app.py`). You can set `INVOICE_PORT` to change the listening port from the default `5000` (source: `README.md`, `app.py`).

## Consumers

[Needs input: Who are the consumers of the Invoice API?]

## Authentication

The service does not implement authentication or authorization checks on any route (source: `app.py`).

[Needs input: Is authentication required for these endpoints, and if so, what mechanism should be used?]

## Endpoints

### `GET /api/invoices`

* **Method:** `GET` (source: `app.py`)
* **Path:** `/api/invoices` (source: `app.py`)
* **Input:** None (source: `app.py`)
* **Output:** `200 OK` with a JSON array of all invoice objects in `INVOICES` (source: `app.py`)
* **Errors:** None explicitly handled (source: `app.py`)
* **Permission:** None (source: `app.py`)

### `POST /api/invoices`

* **Method:** `POST` (source: `app.py`)
* **Path:** `/api/invoices` (source: `app.py`)
* **Input:** JSON body containing `customer` (string) and `amount_cents` (integer) (source: `app.py`)
* **Output:** `201 Created` with the created invoice object: `{"id": invoice_id, "customer": data["customer"], "amount_cents": data["amount_cents"], "status": "draft"}` (source: `app.py`)
* **Errors:** `400 Bad Request` with `{"error": "customer and amount_cents are required"}` if `customer` is missing or falsy, or if `amount_cents` is not an `int` (source: `app.py`)
* **Permission:** None (source: `app.py`)

### `POST /api/invoices/<int:invoice_id>/send`

* **Method:** `POST` (source: `app.py`)
* **Path:** `/api/invoices/<int:invoice_id>/send` (source: `app.py`)
* **Input:** `invoice_id` integer path parameter (source: `app.py`)
* **Output:** `200 OK` with the updated invoice object with `"status": "sent"` (source: `app.py`)
* **Errors:** `404 Not Found` with `{"error": "not found"}` if `invoice_id` does not exist in `INVOICES` (source: `app.py`)
* **Permission:** None (source: `app.py`)

## Errors

* `400 Bad Request`: Returned by `create_invoice` as `{"error": "customer and amount_cents are required"}` when `customer` is missing or falsy, or `amount_cents` is not an `int` (source: `app.py`).
* `404 Not Found`: Returned by `send_invoice` as `{"error": "not found"}` when `invoice_id` is not in `INVOICES` (source: `app.py`).

## Versioning

The API does not use versioning; routes are exposed directly under `/api/invoices` (source: `app.py`).

[Needs input: Is an API versioning strategy required?]

## Limits

The service does not enforce rate limits, pagination, or payload size limits (source: `app.py`). Because `INVOICES` is stored in memory, data does not persist across service restarts (source: `app.py`).

[Needs input: Are there rate limits, pagination limits, or maximum amount_cents limits?]

## Open questions

* [Needs input: Who are the consumers of the Invoice API?]
* [Needs input: Is authentication required for these endpoints, and if so, what mechanism should be used?]
* [Needs input: Is an API versioning strategy required?]
* [Needs input: Are there rate limits, pagination limits, or maximum amount_cents limits?]
