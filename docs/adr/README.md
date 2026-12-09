# Architecture decision records

One short file per significant decision: context, options considered, decision, consequences.

Decisions already taken that should be recorded here:
- AWS Mumbai region with DR in Hyderabad
- RDS for Oracle as the relational database
- Weaviate on EC2 as the vector database, bring-your-own vectors
- Self-hosted embedding model and LLM (no Bedrock)
- Interfaces and config for all AI components
- Canary rollout for LLMs by config weights
- Separate servers for logging, audit and evaluation
- Docker, with env files per environment and secrets in Secrets Manager

Open decisions: Docker on EC2 vs ECS; Terraform vs CloudFormation/CDK; Oracle licence model.
