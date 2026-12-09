# Lead intake and profile

Ingests leads from lead channels, core banking, CRM and partners; de-duplicates them; builds one customer profile per lead.

**Inputs:** Lead channels, core banking, CRM feeds

**Outputs:** Customer profile; `lead.received` event to the consent gate

**Rules**
- No business logic from other services; communicate via events or APIs only.
- Every decision is written to the event log for audit.
- No real customer data outside production.

Will contain: `src/`, `tests/`, `Dockerfile`, this README.
