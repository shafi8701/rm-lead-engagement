# AI interfaces

Contracts that every implementation must follow:

- `EmbeddingProvider`: text to vectors; reports model, version, dimensions
- `Chunker`: splits documents into chunks with metadata
- `LLMProvider`: generates text from prompt and context
- `VectorStore`: save, search, delete vectors
- `Reranker` (optional): re-orders search results
- `PromptTemplate`: loads versioned prompts from `config/ai/prompts/`
- `Evaluator`: scores an output for the evaluation engine
