# Evaluation engine

Separate servers that evaluate what the system produced, using audit events.

Checks (each a pluggable evaluator from `shared/ai/evaluators/`, switched on by `config/evaluation/`):
- LLM answers: grounded in retrieved content, no personal data leakage, approved wording only
- Canary comparison: stable vs canary on quality, errors, latency, customer reactions; breaches trigger automatic rollback via AWS AppConfig
- Messages: templates and RM free text against compliance rules
- Scoring and recommendation: drift and fairness across segments

Sampling rates are set per environment. Any LLM-as-judge uses its own keys per environment.

Open question: flag-and-rollback only, or also block an answer in real time.
