# Environment files

One env file per environment for Docker:
- `.env.example` (committed: every variable name, no values)
- `.env.dev`, `.env.qa`, `.env.uat`, `.env.prod` (not committed; listed in `.gitignore`)

Env files hold non-secret settings and the **names** of secrets, for example `rmle/qa/llm/chatbot`. The container fetches the value from Secrets Manager at start-up. LLM keys are different per environment.
