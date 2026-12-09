# Shared AI layer

Every AI component sits behind an interface and is chosen by config (`config/ai/`). Services ask for a pipeline (for example `faq_answers`), not for a specific model.

| Folder | Holds |
|---|---|
| `interfaces/` | The contracts |
| `providers/` | Implementations |
| `routing/` | Weighted canary routing |
| `evaluators/` | Quality and compliance checks |
| `registry/` | Wires implementations from config at startup |

Every LLM and embedding call records model, version and prompt version to the event log.
