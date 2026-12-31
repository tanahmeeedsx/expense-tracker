# Database Backup and Restore Drill

## Purpose
Prove that backups are usable and recovery steps are understood.

## Safety
Run the drill in an isolated non-production environment. Never restore over production data during a practice exercise.

## Procedure
1. Identify the backup timestamp, database version, and encryption/key dependencies.
2. Verify backup integrity and access permissions.
3. Restore into a fresh isolated database instance.
4. Run schema checks and representative read-only queries.
5. Compare recovered record counts or application-level invariants with expected values.
6. Record elapsed recovery time and any data gap.

## Exit criteria
The application can connect to the restored database, critical queries succeed, and measured RTO/RPO are documented. A backup is not proven until a restore has been tested.