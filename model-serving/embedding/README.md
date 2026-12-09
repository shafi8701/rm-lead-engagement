# Embedding model

Serves the bank's own open-source embedding model (to be chosen after testing on the bank's content, including English and Hindi/Hinglish).

- EC2, GPU or CPU depending on model size and volume.
- Model files in S3.
- Every model version needs a new Weaviate collection (for example `faq_v1` -> `faq_v2`); vectors from different models are never mixed.
