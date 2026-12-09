# Evaluators

Pluggable checks used by the evaluation engine:
- groundedness
- pii_leakage
- policy_rules (approved wording, no mis-selling, insurance never a loan condition)
- canary_compare
- drift and fairness

Switched on and sampled via `config/evaluation/`.
