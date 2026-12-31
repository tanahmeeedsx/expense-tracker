# Transaction Consistency Rules

## Invariants
Define which fields must change atomically, such as a transaction record and its related balance or ledger entry. Prefer deriving balances from an immutable ledger where practical.

## Implementation
- Use database transactions for related writes.
- Enforce uniqueness and referential integrity in the database.
- Handle concurrent updates with appropriate locking or optimistic version checks.
- Make retry behavior safe and idempotent.
- Keep monetary values in exact decimal or integer minor units, never binary floating point.

## Tests
Cover rollback, duplicate requests, concurrent edits, insufficient funds/business constraints, and serialization failures.