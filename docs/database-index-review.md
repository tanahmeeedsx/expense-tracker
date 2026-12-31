# Database Index Review Guide

## Workflow
1. Identify slow or frequent queries using approved database statistics.
2. Inspect query plans with representative parameters.
3. Check existing indexes and write amplification.
4. Design the smallest index that supports the actual filter/order pattern.
5. Evaluate index build impact and locking behavior for the database engine.

## Validation
Compare execution plans, latency, rows scanned, storage, and write performance before and after. Remove unused indexes only after an observation window and owner review.