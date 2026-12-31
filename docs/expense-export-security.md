# Expense Export Security Guidance

## Authorization
Authorize export requests against the authenticated user or tenant on the server. Never trust client-supplied owner IDs or arbitrary query filters.

## Data handling
Export only requested fields, escape spreadsheet formula-leading values, and avoid embedding secrets or internal identifiers. Apply row and file-size limits.

## Delivery
Use private storage and short-lived download links. Audit export creation and access. Apply retention and deletion policies to generated files.

## Tests
Cover cross-user exports, formula injection, oversized requests, expired links, and concurrent export jobs.