# Expense Import Validation Guidance

## Input handling
Treat CSV and spreadsheet imports as untrusted. Enforce file size, row count, encoding, and column limits. Validate date, currency, amount, and category fields against explicit rules.

## Integrity
Preview parsed rows before commit. Report row-level validation errors without exposing other users' data. Use idempotency or duplicate detection to prevent accidental re-import.

## Security
Neutralize spreadsheet formula injection in exported error reports. Store uploaded files privately and apply retention limits.

## Tests
Cover malformed encodings, huge files, duplicate rows, invalid currencies, formula payloads, and partial import rollback.