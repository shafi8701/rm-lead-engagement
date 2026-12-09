# WhatsApp engagement

Sends approved template messages chosen by band and product, routes replies to the assigned RM, runs the chatbot for first-level questions, and respects the 24-hour window.

**Inputs:** Allocated leads; templates (`config/whatsapp/templates/`); LLM and FAQ pipeline via `shared/ai/`

**Outputs:** WhatsApp messages; message events (sent, delivered, read, replied, opted out)

**Rules**
- No business logic from other services; communicate via events or APIs only.
- Every decision is written to the event log for audit.
- No real customer data outside production.

Will contain: `src/`, `tests/`, `Dockerfile`, this README.
