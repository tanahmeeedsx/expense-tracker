# Soft Delete and Retention Policy

## Data lifecycle
Define which records require reversible soft deletion, which can be permanently removed, and how legal or business retention applies.

## Implementation
- Use explicit deletion timestamps and actor metadata where justified.
- Exclude deleted records consistently from normal queries.
- Enforce authorization on restore and permanent deletion.
- Define retention jobs and audit their results.
- Ensure backups and exports follow documented retention rules.

## Tests
Cover duplicate deletion, restore, permanent purge, cross-user access, and retention boundary dates.