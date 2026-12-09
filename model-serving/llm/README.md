# LLM

Serves the bank's own LLM for chatbot answers.

- Several versions can run at once for canary rollout (weights in `config/canary/`).
- Separate keys per environment, held in Secrets Manager.
