# Common libraries (utilities)

Generic helpers used across services, organised by topic.

| Folder | Holds |
|---|---|
| `config/` | Load and validate env and YAML config |
| `logging/` | Standard log and audit event client, correlation ID |
| `security/` | PII masking, encryption helpers, token checks |
| `http/` | API client with retries and timeouts |
| `validation/` | Mobile number, PAN format, input checks |
| `dates/` | IST time zone, business-day calculations |
| `errors/` | Standard error types and responses |

Rules: no business logic; used by two or more services; tested and documented; versioned as a whole.
