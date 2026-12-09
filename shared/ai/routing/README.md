# Canary routing

Sends each LLM request to a route by weight from `config/canary/`.

- Sticky by conversation ID, so a customer stays on one model per chat.
- Every response is tagged with its route and version.
- Weight changes (20 -> 40 -> 60 -> 100) are config changes via AWS AppConfig, no redeploy.
- Embedding models are not split by percentage; they switch by collection.
