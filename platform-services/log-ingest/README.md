# Log ingest service

Separate servers that collect operational logs from every service for debugging and monitoring.

- Stores in CloudWatch or OpenSearch with short retention.
- Every log line carries the correlation ID that follows a lead across services.
- Operational logs are not the legal audit record; see `audit/`.
