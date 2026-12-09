# model-serving

The bank's own models, hosted on their own EC2 servers inside the private VPC. No customer text leaves the bank's AWS account.

| Folder | Holds |
|---|---|
| `embedding/` | Embedding model server |
| `llm/` | LLM server for the chatbot |

Services never call these directly; they go through the interfaces in `shared/ai/`.
