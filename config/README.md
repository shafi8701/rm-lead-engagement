# config

All settings. Code reads config; it never hard-codes these values.

| Folder | Holds |
|---|---|
| `env/` | Env files per environment (dev, qa, uat, prod) |
| `ai/` | Models, chunking, pipelines per environment; versioned prompts |
| `canary/` | LLM route weights, rollout stages, rollback thresholds |
| `evaluation/` | Evaluators on/off, sampling rates |
| `schema/` | Validation schemas for all config |
| `whatsapp/templates/` | Versioned WhatsApp templates and Meta approval status |
| `catalogue/` | Product catalogue |
| `scoring/` | Signal weights, band thresholds, RM capacity rules |
| `policy/` | Consent and policy rules |

Secrets (LLM keys, DB passwords) are never stored here; config holds only secret names in AWS Secrets Manager.
