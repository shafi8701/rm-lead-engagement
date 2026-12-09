# Scoring engine

Calculates the pre-contact conversion score for every gated lead, with the top three plain-language reasons. Runs in parallel with recommendation.

**Inputs:** Customer profile and signals; weights from `config/scoring/`

**Outputs:** Score, probability, reasons, score version

**Rules**
- No business logic from other services; communicate via events or APIs only.
- Every decision is written to the event log for audit.
- No real customer data outside production.

Will contain: `src/`, `tests/`, `Dockerfile`, this README.
