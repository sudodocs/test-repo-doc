---
type: runbook
state: built
status: draft
owner: "Test Writer"
covers: []
requirements: []
---
# Invoice service runbook

## Start the service
Run `python app.py`. It listens on port 5000 unless `INVOICE_PORT` is set.

## Failure
If a create request returns 400, check that `customer` and `amount_cents` are sent.
