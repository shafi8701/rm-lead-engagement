# RM WhatsApp Lead Engagement

Phase-1 system that helps personal-loan Relationship Managers (RMs) find likely, high-value customers, recommend suitable products (credit cards and insurance alongside the personal-loan offer) and reach consented customers on WhatsApp.

Scope of phase 1 ends at the first WhatsApp conversation. Document collection, e-KYC and LOS handoff are later phases.

## Where to start
- Requirements: `docs/requirements/`
- Architecture (context, logical, data flow, sequence, AWS deployment): `docs/architecture/`

## Top-level folders
| Folder | Holds |
|---|---|
| `docs/` | Requirements, architecture, decision records, runbooks |
| `services/` | Business-logic services, one per building block |
| `platform-services/` | Supporting services on separate servers: analytics, logging, audit, evaluation |
| `model-serving/` | The bank's own embedding model and LLM |
| `web/` | RM workbench front end |
| `shared/` | Code reused by services: AI interfaces, events, contracts, common libraries |
| `config/` | Per-environment settings and business configuration |
| `data/` | Oracle and Weaviate schemas, synthetic seed data |
| `docker/` | Docker Compose files and base images |
| `infra/` | Infrastructure as code for AWS |
| `pipelines/` | CI/CD, including canary releases |
| `tests/` | Integration, contract, end-to-end, performance and evaluation tests |
| `scripts/` | Operational scripts run by hand |

## Key decisions
- Hosting: AWS, Mumbai region (ap-south-1), DR in Hyderabad (ap-south-2).
- App servers: Docker on EC2. Relational DB: Amazon RDS for Oracle. Vector DB: Weaviate on EC2.
- Embeddings and LLM: the bank's own models, self-hosted on AWS (no Bedrock).
- AI components are behind interfaces and chosen by config.
- Canary releases for LLMs: 20% -> 40% -> 60% -> 100%, changed by config.
- Logging, audit and evaluation run on separate servers.
- Environments: dev, qa, uat, prod. Secrets live in AWS Secrets Manager, never in Git.

## Status
Structure only. No code yet.
