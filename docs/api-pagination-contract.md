# API Pagination Contract

## Contract
Use a consistent pagination model across list endpoints. Define the default page size, maximum page size, stable sort order, and behavior for invalid values.

## Reliability
- Apply a server-side maximum to prevent unbounded responses.
- Use deterministic ordering with a unique tie-breaker.
- Return pagination metadata consistently.
- Prefer cursor pagination for large or frequently changing datasets.
- Validate filters and avoid leaking records across user or tenant boundaries.

## Tests
Cover empty results, first and last page, invalid cursor, maximum page size, duplicate sort values, and concurrent inserts. Document compatibility expectations before changing response fields.