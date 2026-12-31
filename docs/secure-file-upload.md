# Secure File Upload Guidance

## Validation
Treat filenames, MIME types, and file contents as untrusted. Enforce size limits, allow-list required formats, inspect actual file signatures, and generate server-side storage names.

## Storage
Keep uploads outside executable web roots or in private object storage. Enforce per-user authorization for retrieval and use short-lived signed URLs when appropriate.

## Processing
Scan files where supported, isolate parsers, and avoid trusting client-provided metadata. Apply retention and deletion policies.

## Tests
Cover oversized files, spoofed extensions, path traversal strings, duplicate names, unauthorized downloads, and interrupted uploads.