# Financial Data Audit Trail

## Requirements
Record security-relevant changes to financial records with actor, action, target identifier, timestamp, and correlation/request ID.

## Integrity
- Keep audit events append-only for application roles.
- Store before/after values only when justified; redact credentials and sensitive fields.
- Use UTC timestamps and a consistent event schema.
- Restrict access to audit data and monitor access itself.
- Define retention and export procedures.

## Verification
Test create, update, delete, failed authorization, and concurrent updates. Confirm audit records cannot be modified through ordinary application endpoints.