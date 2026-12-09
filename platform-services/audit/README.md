# Audit and compliance service

Separate servers that keep the legal record: consent, messages, scores, recommendations, allocations, model and prompt versions, RM actions.

- Own RDS for Oracle instance (migrations in `data/oracle/audit/`) plus S3 with Object Lock.
- Each record is hash-chained to the previous one, so tampering is detectable.
- Core-system administrators have no write access.
- Used by compliance to review trails.
- Routes audit events to the evaluation engine.
- Retention follows the bank's records policy (to be confirmed).
