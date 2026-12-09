# Registry

Reads `config/ai/` and `config/canary/` at startup, validates them against `config/schema/`, and plugs in the right implementations. A bad setting fails fast at startup.
