# Authorization Boundary Checklist

## Core rules
- Derive the authenticated user/tenant from trusted server-side identity, not request body fields.
- Enforce object-level authorization on every read, update, and delete.
- Scope database queries by tenant/user before returning records.
- Deny by default and validate role changes server-side.
- Avoid exposing whether another user's private resource exists.

## Tests
Attempt cross-user access by changing IDs, nested resource references, filters, and export endpoints. Test both successful owner access and denied non-owner access. Log authorization failures without leaking sensitive record content.