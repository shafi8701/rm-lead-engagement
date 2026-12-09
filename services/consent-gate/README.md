# Consent and policy gate

Blocks any lead without WhatsApp opt-in, screens DND numbers and opt-outs, and drops leads failing hard policy rules. Nothing is kept or scored without consent.

**Inputs:** Customer profile, consent register, policy rules (`config/policy/`)

**Outputs:** Pass/fail decision with reason; on pass, events to scoring and recommendation (in parallel)

**Rules**
- No business logic from other services; communicate via events or APIs only.
- Every decision is written to the event log for audit.
- No real customer data outside production.

Will contain: `src/`, `tests/`, `Dockerfile`, this README.
