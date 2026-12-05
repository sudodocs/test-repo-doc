---
type: software-architecture
state: built
status: draft
owner: "Anchal Sinha"
covers: []
requirements: []
---

# Invoice service architecture

## Overview
The invoice service is a single Flask application that keeps invoices in memory.

## API
- `GET /api/invoices` lists every invoice.
- `POST /api/invoices` creates an invoice from `customer` and `amount_cents`.
- `POST /api/invoices/<id>/send` marks a draft as sent. A sent invoice cannot be edited.
- `DELETE /api/invoices/<id>` removes an invoice.

## Configuration
Set `INVOICE_PORT` to change the port. The default is 5000.
