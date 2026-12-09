# Canary config

Per environment: LLM routes and weights, rollout stages (20 -> 40 -> 60 -> 100), hold period per stage, sticky routing key and automatic rollback thresholds.

Applied through AWS AppConfig so weights change without a redeploy. Open question: automatic stage promotion or manual approval per stage.
