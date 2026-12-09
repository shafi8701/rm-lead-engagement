# Analytics service

Separate service used by team leaders to view performance: funnel, reply rates by band and product, RM productivity, control-group lift.

- Fed by events from the message bus into the analytics store (Redshift or S3 + Athena).
- Receives totals without personal identifiers.
- Never queries the core Oracle database directly.
