# Product recommendation

Recommends up to two credit card or insurance products alongside the personal-loan offer, using eligibility and suitability rules. Runs in parallel with scoring.

**Inputs:** Customer profile; product catalogue (`config/catalogue/`); Weaviate similarity search

**Outputs:** Recommended products with reasons

**Rules**
- No business logic from other services; communicate via events or APIs only.
- Every decision is written to the event log for audit.
- No real customer data outside production.

Will contain: `src/`, `tests/`, `Dockerfile`, this README.
