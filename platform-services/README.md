# platform-services

Supporting services that run on their own, separate servers. They receive events from the message bus and never slow the customer journey.

| Service | Job |
|---|---|
| `analytics/` | Dashboards and targets for team leaders; totals only, no personal identifiers |
| `log-ingest/` | Operational logs for engineers |
| `audit/` | Legal record of who did what and when; own Oracle instance; tamper-evident |
| `evaluation-engine/` | Quality and compliance checks; drives canary rollback |
