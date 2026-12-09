# Band and allocation

Waits for both score and recommendation, sets the Hot / Warm / Cold band, and assigns the lead to an RM by territory, band and capacity. Handles team-leader overrides and SLA re-allocation.

**Inputs:** Score, recommendation, RM capacity rules (`config/scoring/`)

**Outputs:** Band, assigned RM, lead in the RM workbench list

**Rules**
- No business logic from other services; communicate via events or APIs only.
- Every decision is written to the event log for audit.
- No real customer data outside production.

Will contain: `src/`, `tests/`, `Dockerfile`, this README.
